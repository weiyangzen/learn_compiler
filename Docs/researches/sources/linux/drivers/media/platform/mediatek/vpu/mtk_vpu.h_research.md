# Research: sources/linux/drivers/media/platform/mediatek/vpu/mtk_vpu.h

## Purpose
This header defines the public kernel-facing API for the MediaTek VPU platform device. The VPU is described as a small processor that coordinates video codec, scaler, and color-conversion hardware through shared memory and inter-processor interrupts.

## Important APIs/data structures
The key callback type is `ipi_handler_t`, invoked with payload data, length, and private state. `enum ipi_id` names firmware/kernel channels for VPU init, H.264/VP8/VP9 decode, H.264/VP8 encode, and MDP. `enum rst_id` identifies watchdog reset clients for encoder, decoder, and MDP. Exported declarations cover IPI registration/sending, VPU platform-device discovery, watchdog handler registration, decoder/encoder capability queries, firmware boot, and DTCM/DMEM address mapping.

## Control flow
Client drivers first obtain the VPU platform device with `vpu_get_plat_device`, register IPI handlers with `vpu_ipi_register`, then use `vpu_ipi_send` for request/response flows. Firmware startup is represented by `vpu_load_firmware`, after which `IPI_VPU_INIT` is delivered by firmware rather than sent by the application processor.

## Dependencies
The header depends on `linux/platform_device.h` and uses kernel integer types such as `u32`. Implementations and users must agree on the IPI IDs, reset IDs, and shared-memory address semantics.

## Integration points
The interface is designed for MediaTek video decode, encode, and MDP drivers that need firmware messaging, capability discovery, and watchdog reset callbacks. The IPI handler is documented as interrupt-context execution, so consumers must integrate with bottom halves or worker threads for sleepable work.

## Risks
The API relies on numeric enum stability between AP-side drivers and VPU firmware. `vpu_ipi_send` is documented as thread-safe, but handlers are interrupt-context callbacks, so misuse can introduce sleeping-in-atomic bugs. Memory mapping through `vpu_mapping_dm_addr` needs strict validation of firmware-provided DTCM/DMEM addresses.

## Test/build signals
Build coverage comes from clients that include this header and from the VPU implementation that provides these symbols. Runtime validation requires firmware load, IPI round trips for each channel, watchdog reset callback delivery, and capability-query consistency.
