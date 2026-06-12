# Research: sources/linux/drivers/pnp/pnpbios/bioscalls.c

## Purpose
This file implements the low-level 32-bit kernel to 16-bit protected-mode PnP BIOS call bridge and wrappers for PnP BIOS service functions.

## Important APIs/data structures
- `pnp_bios_callpoint` stores the BIOS entry offset/selector.
- `pnp_bios_callfunc` is an assembly thunk using a far call/return sequence.
- `call_pnp_bios()` serializes BIOS calls, sets temporary GDT descriptors, calls the thunk, and detects fatal BIOS faults.
- Public wrappers include `pnp_bios_dev_node_info()`, `pnp_bios_get_dev_node()`, `pnp_bios_set_dev_node()`, `pnp_bios_get_stat_res()`, `pnp_bios_isapnp_config()`, `pnp_bios_escd_info()`, `pnp_bios_read_escd()`, and `pnp_bios_dock_station_info()`.
- `pnpbios_calls_init()` initializes callpoint and GDT descriptor bases from the BIOS installation structure.

## Control flow
After PNPBIOS core finds a valid `$PnP` structure, it calls `pnpbios_calls_init()`. Each service wrapper checks BIOS presence, prepares BIOS arguments and transfer segment descriptors, invokes `call_pnp_bios()`, and logs non-success status through `pnpbios_print_status()`. `call_pnp_bios()` disables interrupts under a spinlock because PnP BIOS calls are not reentrant and may be IRQ-sensitive, then restores GDT state after the call.

## Dependencies
The file is x86-specific and depends on GDT descriptor manipulation, protected-mode selectors, page address conversion, spinlocks, SMP CPU-local GDT access, and PNPBIOS data structures from `pnpbios.h`.

## Integration points
`pnpbios/core.c` uses these wrappers for enumeration and runtime protocol callbacks. `pnpbios/proc.c` uses them for procfs status, ESCD, and node access. Fatal BIOS fault state is shared through exported global variables used by architecture fault handling.

## Risks
This is high-risk legacy firmware code: BIOS calls can fault, corrupt registers, require IRQs disabled, or fail on current-configuration access. Transfer buffers are exposed with large descriptor limits, so wrapper arguments must be correct. `pnp_bios_is_utter_crap` permanently disables calls after a fatal fault.

## Test/build signals
Build is limited to `CONFIG_PNPBIOS` on supported 32-bit x86. Runtime signals include successful node-info calls, meaningful status logging for failed services, and stable operation without triggering the fatal BIOS warning. DMI/boot-parameter disable paths should prevent any calls.
