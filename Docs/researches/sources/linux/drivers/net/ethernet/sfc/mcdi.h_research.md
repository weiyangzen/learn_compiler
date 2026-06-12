# Research: sources/linux/drivers/net/ethernet/sfc/mcdi.h

## Purpose

`mcdi.h` is the public interface and protocol helper header for SFC MCDI users. It defines the MCDI state/mode model, per-NIC MCDI storage, hardware-monitor and MTD wrapper structures, RPC/event function declarations, and a large set of buffer access macros that safely read and write fields described by `mcdi_pcol.h`.

## Important APIs and Data Structures

- `enum efx_mcdi_state` models request ownership: quiescent, running sync, running async, proxy wait, and completed.
- `enum efx_mcdi_mode` selects completion strategy: polling, event completion, or fail-fast mode.
- `struct efx_mcdi_iface` stores request state, mode, wait queues, locks, sequence number, response metadata, async queue/timer, optional logging buffer, and proxy authorization state.
- `struct efx_mcdi_mon` stores hwmon DMA buffer, update lock/cache timestamp, dynamic sysfs attributes, and hwmon attribute groups.
- `struct efx_mcdi_mtd_partition` augments generic MTD partition state with NVRAM partition type, firmware subtype, and update-in-progress flag.
- `struct efx_mcdi_data` embeds `efx_mcdi_iface`, optional monitor state, and function flags returned by driver attach.
- `efx_mcdi_rpc*()`, `efx_mcdi_mode_*()`, `efx_mcdi_process_event()`, and numerous command helper prototypes define the external call surface.
- `MCDI_DECLARE_BUF`, `MCDI_PTR`, `MCDI_SET_DWORD`, `MCDI_DWORD`, `MCDI_ARRAY_*`, and related macros hide byte offsets, alignment checks, endian conversion, and variable-array sizing.

## Control Flow

The header does not execute control flow itself, but it constrains how MCDI call sites construct commands. Callers allocate dword-aligned buffers with `MCDI_DECLARE_BUF`, populate fields using `MCDI_SET_*` or `MCDI_POPULATE_*`, issue an RPC through `efx_mcdi_rpc()` or a specialized helper, and decode responses with matching `MCDI_*` accessors. The inline `efx_mcdi()` and `efx_mcdi_mon()` helpers recover per-NIC MCDI substructures and assert that `efx->mcdi` exists.

## Dependencies

The header depends on protocol constants and field layouts from `mcdi_pcol.h`, EFX dword/qword packing helpers from the surrounding driver headers, Linux synchronization and device types already visible through included driver headers, and optional configuration symbols `CONFIG_SFC_MCDI_MON` and `CONFIG_SFC_MTD`.

## Integration Points

Every MCDI user in this SFC driver family relies on this header for command encoding and function declarations. `mcdi.c` implements most core declarations, `mcdi_mon.c` implements monitor declarations, filter and queue setup code use the buffer macros for firmware commands, and MTD integration uses `efx_mcdi_mtd_partition` and related prototypes. Capability checks are standardized through `efx_has_cap()`, which delegates to the NIC type's `check_caps` method.

## Risks

The macros use compile-time field-size and alignment checks, but still perform pointer arithmetic into caller-owned buffers. A caller that passes too small a buffer, uses a field from the wrong command, or ignores variable-array length checks can still cause malformed commands or invalid reads. Several macros assume 32-bit dword alignment even for 64-bit protocol fields because MCDI buffers are dword-oriented. State and mode enums must stay synchronized with the implementation in `mcdi.c`; adding a new state or mode without updating transition code would be dangerous.

## Test and Build Signals

Build signals include successful compilation across configurations with and without `CONFIG_SFC_MCDI_MON`, `CONFIG_SFC_MTD`, and `CONFIG_SFC_MCDI_LOGGING` users. The most valuable test signal is widespread MCDI command coverage because the accessor macros are exercised by nearly every management command. Static build failures from `BUILD_BUG_ON` are intentional signals that protocol layout assumptions, buffer sizes, or field widths have changed.
