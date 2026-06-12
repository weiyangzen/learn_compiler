# Research: sources/linux/drivers/edac/i3000_edac.c

## Purpose
This driver supports Intel 3000/3010 memory hub controllers. It maps the controller MMIO window, infers channel interleaving and DIMM geometry from rank boundary/attribute registers, polls ECC status, reports corrected and uncorrected DRAM errors to EDAC core, and optionally attaches a generic EDAC PCI parity controller.

## Important APIs/Data Structures
- Error decode helpers: `deap_pfn()`, `deap_offset()`, `deap_channel()`.
- `struct i3000_error_info`: cached status, address, syndrome, and second status read.
- Runtime functions: `i3000_get_error_info()`, `i3000_process_error_info()`, `i3000_check()`.
- Topology helpers: `i3000_is_interleaved()` and `i3000_probe1()`.
- Module/device lifecycle: `i3000_init_one()`, `i3000_remove_one()`, `i3000_init()`, `i3000_exit()`.

## Control Flow
Probe maps MCHBAR, reads rank attribute and boundary tables for both channels, decides whether the system is interleaved, allocates an EDAC MC object with one or two channels, and fills csrow/DIMM page ranges from DRB cumulative sizes. It clears any preexisting ECC status bits, registers the MC with EDAC, and then tries to create a generic EDAC PCI controller for parity reporting. Runtime polling uses `i3000_get_error_info()` to read `ERRSTS`, address pointers, and syndrome twice because a CE can be overwritten by a UE between reads. `i3000_process_error_info()` resolves PFN, offset, row, and channel and reports either a CE, a UE, or a special "UE overwrote CE" condition.

## Dependencies
- PCI config-space access, temporary MMIO mapping through `ioremap`, and EDAC MC/PCI core.
- Internal declarations from `edac_module.h`.

## Integration Points
- Registers with EDAC MC core and optionally with the generic EDAC PCI parity layer.
- Uses global `edac_op_state` through `opstate_init()` for poll/NMI policy alignment.

## Risks
- Error capture is explicitly racy at the hardware interface; the driver compensates with double reads but may still lose CE detail when a UE arrives.
- Memory topology is inferred from controller registers only and may not reflect board-specific quirks.
- The module has fallback logic for manual device lookup if PCI driver registration did not bind normally, which adds nonstandard lifecycle complexity.

## Test/Build Signals
- `module_param(edac_op_state)` exposes poll vs NMI mode selection.
- Successful runtime behavior is visible through EDAC MC registration and optional PCI parity controller creation.
- No self-tests exist; error handling is validated through actual hardware events or platform diagnostics.
