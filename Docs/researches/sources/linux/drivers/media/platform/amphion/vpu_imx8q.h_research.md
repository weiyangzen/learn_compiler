# Research: sources/linux/drivers/media/platform/amphion/vpu_imx8q.h

## Purpose

This header defines i.MX8Q-family VPU register offsets, hardware topology constants, firmware system-configuration layout, and SoC glue function prototypes used by parent, core, RPC, and Malone decoder code.

## Important APIs/Data Structures

- Register macros define SCB, XMEM, cache, decoder, encoder, MFD, HIF/SIF/MCX, pixel interface, and block-control offsets.
- Hardware topology macros define maximum Malone/Windsor units, IRQ pins, command/message/timer IRQ arrays, and stream limits.
- `struct vpu_rpc_system_config` is the firmware-visible hardware layout structure containing unit base addresses, IRQ pins/targets, clocks, timers, GIC/UART, DPV/pixel interface, trace settings, heap/cache bases, and unit counts.
- Function prototypes cover setup, reset, common system config, core boot/power/firmware-load hooks, memory-region checking, codec checking, and format checking.

## Control Flow

- `vpu_drv.c` parent resources call setup/reset prototypes from this header.
- `vpu_core.c` and `vpu_rpc.c` call boot, power-state, firmware-load, codec, and memory validation hooks through `vpu_iface_ops`.
- Firmware-specific adapters allocate and fill `struct vpu_rpc_system_config` before firmware boot/configure paths need hardware layout.
- Format enumeration and core probe can call the codec/format checks to hide unsupported hardware or disabled fuses.

## Dependencies

- Requires shared VPU types such as `struct vpu_dev`, `struct vpu_core`, and `enum vpu_core_type` from `vpu.h`.
- Uses DMA address and V4L2 pixel-format types through included driver headers.
- Implemented by `vpu_imx8q.c`; consumed by `vpu_drv.c`, `vpu_rpc.c`, and `vpu_malone.c`.

## Integration Points

- The system-config struct is embedded in the Malone firmware interface and likely mirrored by encoder firmware interfaces.
- Register offset macros are used directly in i.MX8Q setup and Malone stream-buffer register mapping.
- Codec/format checks are part of the common interface dispatch selected in `vpu_rpc.c`.

## Risks

- This header encodes a firmware ABI. Reordering or resizing `struct vpu_rpc_system_config` fields would break firmware communication.
- Register constants are not self-validating and must match the compatible SoC.
- Maximum array constants bound firmware-visible loops; mismatches with firmware expectations can leave units or IRQs unconfigured.

## Test/Build Signals

- Build signal: all i.MX8Q users compile against one set of register and system-config definitions.
- Probe signal: hardware-compatible device-tree nodes use these offsets to boot and configure firmware.
- Firmware signal: system config produces valid Malone/Windsor base addresses and IRQ pin layout for the active core id.
