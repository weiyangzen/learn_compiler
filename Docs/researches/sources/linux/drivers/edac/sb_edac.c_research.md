# Research: sources/linux/drivers/edac/sb_edac.c

## Purpose
- Implements the Intel server-memory-controller EDAC driver for Sandy Bridge, Ivy Bridge, Haswell, Broadwell, and Knights Landing/Xeon Phi memory controllers.
- Discovers controller topology from PCI config space, registers one EDAC MC per socket/home-agent combination, and decodes MCE memory errors down to channel/rank and, on some platforms, finer DRAM coordinates.

## Important APIs/Data Structures
- Large tables of register offsets (`*_dram_rule`, `*_interleave_list`, `tad_dram_rule`, `rir_*`) and macros like `GET_BITFIELD()` define the decode vocabulary.
- `struct sbridge_pvt` and `struct sbridge_dev` store bound PCI devices, topology info, channel/DIMM geometry, mirroring state, and type-specific function pointers.
- `get_source_id()`, `get_dimm_config()`, and `get_memory_layout()`: discover static topology, capabilities, and address-map rules.
- `get_memory_error_data()` and `get_memory_error_data_from_mce()`: map physical addresses or MCE metadata to socket, HA, channel mask, rank, and optional decoded area text.
- `sbridge_mce_check_error()` and `sbridge_mce_output_error()`: MCE notifier entry and final EDAC-reporting path.
- `sbridge_register_mci()`: central constructor that binds PCI functions, fills type-specific callbacks, sizes DIMMs, and registers the controller.

## Control Flow
- Module init enforces EDAC ownership rules, rejects virtualized environments, matches the CPU family, initializes opstate, probes PCI devices, and registers an MCE decode notifier.
- `sbridge_probe()` gathers all required PCI functions for each memory controller, creates `sbridge_dev` entries, and registers one EDAC MC per discovered controller.
- `sbridge_register_mci()`:
  - Allocates a channel/slot layered `mem_ctl_info`.
  - Selects the type-specific register layout and helper callbacks for the matched CPU family.
  - Binds the relevant PCI functions into the private state.
  - Builds a descriptive `ctl_name` containing source ID and home-agent id.
  - Calls `get_dimm_config()` and `get_memory_layout()` before `edac_mc_add_mc()`.
- `get_dimm_config()` determines memory type, mirroring, lockstep, page policy, DIMM geometry, and per-channel population; `__populate_dimms()` fills `dimm_info` metadata and labels.
- `get_memory_layout()` walks SAD/TAD/RIR tables to record how address ranges are interleaved across sockets and channels.
- Runtime MCE handling filters for valid memory errors with physical addresses, locates the relevant `mem_ctl_info`, and passes the event into `sbridge_mce_output_error()`.
- `get_memory_error_data()` performs the multi-stage decode:
  - Rejects MMIO/TOLM/TOHM gaps.
  - Uses SAD rules to choose socket and HA.
  - Uses TAD rules to derive channel interleave and mirrored/lockstep channel masks.
  - Uses RIR information to identify the target rank.
  - On Broadwell DDR3/DDR4 paths, optionally decodes bank/row/column details as well.
- Exit unregisters MCs, releases PCI devices, and detaches the MCE notifier.

## Dependencies
- Heavy dependencies on x86 CPU matching, machine-check decode infrastructure, PCI config-space access, and EDAC core internals.
- Uses many platform-specific register layouts encoded directly in this file rather than through companion headers.
- Cooperates with GHES/other EDAC owners through `ghes_get_devices()` and `edac_get_owner()`.

## Integration Points
- Uses only CPU-family matching, not platform-driver binding.
- Integrates deeply with the MCE notifier chain; this is the main runtime error source.
- Registers multiple EDAC MC objects when multiple sockets or home agents are present, and binds them to PCI devices discovered during probe.

## Risks
- The address-decode pipeline is intricate and family-specific; a subtle register-layout mistake can misidentify failing channels or ranks.
- There are many platform branches and partial feature differences, so maintenance risk is high when adding new server families.
- Some paths only derive exact bank/row/column for selected families, leaving other reports less precise.
- Probe owns many PCI devices and dynamic allocations; failure unwinding is nontrivial and spread across several helpers.

## Test/Build Signals
- Successful initialization requires passing EDAC ownership checks, CPU-family match, PCI device discovery, DIMM sizing, and `edac_mc_add_mc()` for each controller.
- There is no direct injection path in this file; validation is primarily through MCE-based fault reporting and detailed debug logs.
- The driver advertises its revision string and exposes `edac_op_state`, giving clear operational state during bring-up.
