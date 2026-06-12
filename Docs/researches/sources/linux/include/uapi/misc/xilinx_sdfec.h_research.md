# Research: sources/linux/include/uapi/misc/xilinx_sdfec.h

## Purpose
Defines the user/kernel ioctl ABI for the Xilinx soft-decision FEC character device. The header lets user space configure turbo or LDPC decoding, load LDPC parameter tables, control device run state, select AXI stream ordering/bypass behavior, and read status/statistics.

## Important APIs/Data Structures
- `XSDFEC_START_DEV`, `XSDFEC_STOP_DEV`, `XSDFEC_SET_DEFAULT_CONFIG`, `XSDFEC_IS_ACTIVE`, and `XSDFEC_GET_STATUS` are the lifecycle/status ioctls under `XSDFEC_MAGIC`.
- `struct xsdfec_turbo`, `struct xsdfec_ldpc_params`, `struct xsdfec_config`, `struct xsdfec_status`, `struct xsdfec_irq`, and `struct xsdfec_stats` are the main ABI payloads.
- `enum xsdfec_code`, `xsdfec_order`, `xsdfec_turbo_alg`, `xsdfec_state`, `xsdfec_axis_width`, and `xsdfec_axis_word_include` describe operating modes and AXI stream layouts.
- LDPC table bounds are exposed with `XSDFEC_LDPC_*_TABLE_ADDR_*` and derived table depths for SC, LA, and QC tables.

## Control Flow
- A typical user flow opens the device, obtains `xsdfec_config`, applies turbo parameters or adds LDPC code parameters, configures IRQ behavior, sets ordering/bypass if needed, and starts the hardware.
- Statistics and active state are queried while running; stop or default-config ioctls return the device to a known state.
- LDPC setup is multi-part: user space supplies table sizes plus table addresses through `xsdfec_ldpc_params`, so validation depends on table address ranges and code geometry.

## Dependencies
- Includes only `<linux/types.h>` and relies on Linux ioctl encoding macros from the including environment.
- The ABI is consumed by the Xilinx SDFEC kernel misc driver and by user-space tools that know the device node and hardware-specific FEC parameters.

## Integration Points
- Integrates with the misc/char-device ioctl path; each macro maps to driver-side command handlers keyed by `XSDFEC_MAGIC`.
- The LDPC and turbo structures are the bridge between user-space modem/FEC configuration software and the register/table programming performed by the kernel driver.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The `XSDFEC_SET_BYPASS` ioctl uses `bool` in its encoded type, so ABI consumers must compile with the same UAPI expectations and not substitute differently sized booleans.
- Invalid LDPC table addresses, widths, or offsets could lead to rejected configuration or incorrect hardware programming; reserved fields should remain zeroed.

## Test/Build Signals
- Build signal is successful compilation of user programs including the header and kernel driver code matching the ioctl numbers.
- Runtime signals are successful ioctl returns for configuration/start/stop, non-error status reads, and sane counter changes from `XSDFEC_GET_STATS`.

