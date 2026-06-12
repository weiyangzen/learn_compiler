# Research: sources/linux/drivers/scsi/aha152x.c

## Purpose
`aha152x.c` is a low-level Linux SCSI host driver for Adaptec AHA-152x/AIC-6260 style ISA and PCMCIA-era controllers. It owns controller detection, register setup, interrupt-driven SCSI phase handling, command queuing, error recovery hooks, proc-style diagnostics, and module/kernel-parameter parsing for up to two configured controllers.

## Important APIs/Data Structures
- `struct aha152x_hostdata` stores all per-host runtime state: issue/current/disconnected/done command queues, `spinlock_t lock`, phase/state tracking, synchronous negotiation state, message buffers, transfer counters, I/O port windows, optional ISAPnP device, and host list linkage.
- `struct aha152x_cmd_priv` is allocated as SCSI command private data via `.cmd_size`; it records current buffer pointer, residual, scatterlist cursor, target status/message, sent CDB bytes, and phase flags.
- `struct aha152x_scdata` is attached through `scsi_cmnd.host_scribble` for driver queue linkage, reset completion, and saved error-handler command state.
- `aha152x_driver_template` integrates with the SCSI mid-layer through `queuecommand`, abort/device/bus reset handlers, `bios_param`, proc show/write callbacks, queue limits, SG support, DMA boundary, and command-private size.
- The `states[]` table maps internal bus states (`seldo`, `seldi`, `busfree`, `msgo`, `cmd`, `msgi`, `status`, `datai`, `datao`, `parerr`, `rsti`) to optional init/run/end callbacks.

## Control Flow
Initialization combines explicit command-line/module setup, optional compile-time `SETUP0/SETUP1`, ISAPnP discovery, and BIOS/signature-based autoconfiguration. Each validated setup is reserved with `request_region()` and passed to `aha152x_probe_one()`.

`aha152x_probe_one()` allocates a `Scsi_Host`, initializes hostdata and I/O port aliases, resets the SCSI bus and controller registers, verifies the IRQ with a software interrupt handler, installs the real interrupt handler, registers the host with `scsi_add_host()`, then scans devices.

Normal I/O enters through `aha152x_queue_lck()` and `aha152x_internal_queue()`. The driver initializes command-private state, allocates `host_scribble`, sets up scatter-gather cursor state, appends the command to `ISSUE_SC`, and enables expected interrupts based on current bus state.

Hardware interrupts are intentionally short: `intr()` validates the adapter is still readable, disables controller interrupts, marks service pending, and schedules `aha152x_tq`. The workqueue handler `run()` calls `is_complete()` for each registered host. `is_complete()` loops over pending interrupt causes, updates the bus state with `update_state()`, invokes phase callbacks, completes commands, and re-enables expected interrupts.

Completion happens primarily from `busfree_run()`: it distinguishes completed, aborted, reset, disconnected, and erroneous commands; moves disconnected commands to `DISCONNECTED_SC`; prepares request-sense retry for check condition; frees `host_scribble`; and calls `scsi_done()` or reset completion as appropriate.

## Dependencies
- Linux kernel facilities: modules, I/O port access, IRQs, workqueues, spinlocks, ISAPnP, proc/seq output, memory allocation, delays, list handling.
- SCSI mid-layer: `scsi_cmnd`, `Scsi_Host`, SCSI error handling helpers, transport SPI, tagged command helpers, and geometry helpers.
- Local header `aha152x.h` supplies register offsets, bit definitions, setup/config structures, and I/O macros.

## Integration Points
- Exports `aha152x_probe_one()`, `aha152x_release()`, and `aha152x_host_reset_host()` for the PCMCIA stub path.
- Registers with module init/exit through `module_init(aha152x_init)` and `module_exit(aha152x_exit)`.
- Uses `scsi_add_host()`/`scsi_scan_host()` for discovery and `scsi_remove_host()`/`scsi_host_put()` for teardown.
- Exposes proc-style state via `.show_info` and optional `.write_info`.
- Cooperates with ISAPnP if enabled and stores attached PnP device state in hostdata.

## Risks
- The driver implements a hand-written SCSI phase engine and must keep queue state, interrupt masks, and residual accounting consistent across disconnect/reselect and error paths.
- `host_scribble` lifetime is delicate: it is allocated for normal commands, reused for reset/check-condition flows, and freed from completion/reset paths.
- Error paths call `panic()`/fatal diagnostics in some corruption cases, reflecting low tolerance for impossible queue states.
- ISA-era probing touches fixed I/O ports and optional BIOS memory signatures; incorrect configuration can cause failed probes or shared-IRQ ambiguity.
- Several paths rely on busy waits and `mdelay()`, which is acceptable for old hardware but can be disruptive.

## Test/Build Signals
- Build coverage requires the SCSI mid-layer and platform configuration that includes this legacy driver and its optional ISA/ISAPnP/PCMCIA modes.
- Runtime probe signals include “resetting bus”, “software interrupt ... ok”, adapter vital data, and discovered controller count.
- Functional validation depends on real or emulated AHA-152x-compatible hardware because the core behavior is register and interrupt driven.
- Useful failure signals include invalid setup lines, busy I/O ports, wrong IRQ/software interrupt failure, failed `scsi_add_host()`, and diagnostics from `.show_info`.
