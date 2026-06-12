# Research: sources/linux/arch/parisc/include/uapi/asm/pdc.h

## Purpose
Defines the user-visible PA-RISC PDC firmware command set, return codes, and firmware data structures used to describe hardware and low-level machine state.

## Important APIs/Data Structures
Notable data structures include `hardware_path`, `pdc_module_path`, `pz_device`, `zeropage`, `pdc_chassis_info`, `pdc_coproc_cfg`, `pdc_model`, `pdc_cache_cf`. Important macros/constants include `_UAPI_PARISC_PDC_H`, `PDC_WARN`, `PDC_REQ_ERR_1`, `PDC_REQ_ERR_0`, `PDC_OK`, `PDC_BAD_PROC`, `PDC_BAD_OPTION`, `PDC_ERROR`, `PDC_NE_MOD`, `PDC_NE_CELL_MOD`.

## Control Flow
This header has no executable flow, but it encodes the protocol state machine that firmware callers must follow: select a PDC procedure number, choose a suboperation constant, interpret the return code, and decode any returned structure according to the procedure-specific layout defined here.

## Dependencies
The file mainly depends on the surrounding PA-RISC user ABI remaining stable and, where applicable, on generic UAPI headers that complete the type or constant set.

## Integration Points
These constants and layouts integrate with firmware-facing kernel code such as cache discovery, inventory, chassis handling, crash paths, and QEMU model extraction. User space that mirrors PA-RISC firmware structures also depends on the numeric compatibility preserved here.

## Risks
This is effectively firmware ABI. Renumbering commands or changing structure layouts would break kernel-to-firmware coordination and any user-space tooling that depends on the same documented layouts, and the size of the header also makes accidental drift hard to review.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
