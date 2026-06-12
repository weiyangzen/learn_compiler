# Research: sources/linux/drivers/edac/igen6_edac.c

## Purpose
`igen6_edac.c` is the Intel client SoC In-Band ECC (IBECC) EDAC driver for Elkhart Lake through newer Alder/Raptor/Meteor/Panther/Wildcat-derived parts. It detects whether IBECC exists and is enabled, registers one EDAC controller per present IMC, decodes IBECC error logs into system/channel/DIMM addresses, and handles error delivery through either NMI or MCE-driven interrupt paths plus deferred work.

## Important APIs/data structures
- `struct res_config`: central per-platform description covering IMC count, MCHBAR/TOM masks, IBECC availability tests, error-address translation functions, and register offsets.
- `struct igen6_imc`: per-memory-controller state containing the EDAC controller, mapped MMIO window, DIMM/channel sizing data, and synthetic `device`.
- `struct decoded_addr`: staging structure for system, IMC, channel, and sub-channel decoded addresses.
- `struct ecclog_node`: lightweight work item stored in a lockless list when errors are captured in NMI/MCE context.
- Key routines:
- `igen6_pci_setup()`: validates IBECC support, reads TOLUD/TOM, and gets MCHBAR.
- `igen6_register_mcis()` / `igen6_register_mci()`: discover present controllers and register EDAC objects.
- `igen6_get_dimm_config()`: reads MAD registers to populate DIMM geometry and validate ECC enablement.
- `ecclog_handler()`, `ecclog_work_cb()`, and `igen6_decode()`: capture error logs in hard context and finish address decoding/reporting in workqueue context.
- `register_err_handler()`: chooses MCE or NMI notification depending on platform configuration.

## Control flow
Probe allocates the global private object, selects the `res_config` from the matched PCI ID, validates IBECC presence with a platform-specific predicate, and reads memory-topology globals such as TOLUD and TOM. `opstate_set()` then chooses polling, interrupt, or NMI mode, including a quirk forcing polling on at least one Alder Lake-N SKU.

`igen6_register_mcis()` maps each possible IMC slice at `mchbar + pmc * MCHBAR_SIZE`, skips absent controllers by checking for all-ones decode registers, and registers each live controller with `igen6_register_mci()`. DIMM discovery reads inter-channel, intra-channel, and DIMM characteristics registers, computes short/long DIMM sizes and maps, assigns width and memory type, and verifies that IBECC is actually activated for populated controllers.

If more than one IMC is present, `igen6_mem_slice_setup()` computes the memory-slice hashing configuration needed for address translation. Probe then creates a lockless `gen_pool` used by NMI/MCE context, initializes `irq_work` plus a workqueue callback, registers the chosen error handler, enables ERRCMD CE/UE reporting, and immediately drains any pending logs.

Runtime error handling is deliberately split. `ecclog_handler()` runs in NMI, poll, or MCE context, reads and clears `ECC_ERROR_LOG`, pushes each event into the lockless pool/list, and queues `irq_work`. `ecclog_irq_work_cb()` clears PCI `ERRSTS` in safe context and schedules `ecclog_work_cb()`. The workqueue translates the logged IBECC address into system and IMC views using platform-specific helpers, decodes channel and sub-channel selection from channel-hash registers, and emits the final CE/UE event through `edac_mc_handle_error()`.

## Dependencies
- Linux PCI, MMIO, genalloc, `llist`, `irq_work`, and workqueues.
- EDAC core APIs and `edac_mc.h`.
- x86 MCE or NMI handler infrastructure depending on SoC family.
- Platform-specific address hashing and slice-interleave rules baked into `res_config` and helper functions.

## Integration points
- Registers as a PCI EDAC driver over a very large Intel device ID table.
- Uses EDAC synthetic device IDs for secondary IMCs sharing the same PCI function.
- Integrates with the MCE decode chain on machine-check platforms, or the SERR NMI handler on older ones.
- Exposes a debugfs fault-injection hook under `CONFIG_EDAC_DEBUG` for synthetic CE testing.

## Risks
- Address translation is complex and generation-specific; mistakes in `err_addr_to_sys_addr()`, `err_addr_to_imc_addr()`, or hash decode logic would misattribute DIMM/channel locations.
- Error capture relies on a fixed-size lockless memory pool allocated from a page; bursts of concurrent events can exhaust the pool and drop logs.
- `errcmd_enable_error_reporting()` appears to set `ERRSTS_UE` rather than `ERRCMD_UE` in the enable path, which is likely intentional only if the bit values match but is easy to misread or break.
- Probe and teardown must coordinate MMIO mappings, `irq_work`, workqueue flushing, and handler unregistration correctly to avoid stale callbacks.

## Test/build signals
- Build signals: depends on PCI, EDAC, genalloc, irq_work, optional debugfs, and x86 machine-check/NMI support.
- Probe-time signals: logs IBECC capability, MCHBAR, controller count, DIMM sizes, memory-slice hash data, and revision string.
- Runtime signals: poll or interrupt paths ultimately emit CE/UE events after deferred decode; debug builds can inject a fake CE by writing an address to debugfs.
- Strong regression targets include one- and two-IMC platforms, NMI versus MCE delivery, slice-hash address decode, and pool-exhaustion behavior under repeated faults.
