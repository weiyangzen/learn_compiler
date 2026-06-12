# Research: sources/linux/drivers/staging/media/ipu3/ipu3-abi.h

## Purpose

`ipu3-abi.h` defines the kernel-to-firmware and kernel-to-hardware ABI for the Intel IPU3 imaging unit. It is the internal contract used by the driver when programming IMGU registers, constructing SP/ISP pipeline data, describing firmware binaries, preparing accelerator parameters, and exchanging queues, buffers, events, metadata, and stage descriptors with firmware.

Unlike the UAPI header, this file is not limited to userspace metadata. It includes the UAPI header and then layers firmware-specific register offsets, memory constants, enum domains, packed firmware data structures, and hardware block configuration layouts on top of the public IPU3 parameter structures.

## Important APIs/Data Structures

The file starts with hardware constants: `imgu_addr_t`, IMGU register offsets such as `IMGU_REG_PM_CTRL`, `IMGU_REG_STATE`, `IMGU_REG_ISP_CTRL`, SP register macros, TLB/GDC/IRQ controller registers, stream monitor bits, scaler constants, stripe limits, queue sizes, event encodings, and VMEM/FIFO layout constants. These constants are the low-level vocabulary for MMIO and firmware memory programming.

Important enums define ABI domains: `imgu_abi_frame_format`, `imgu_abi_bayer_order`, OSYS format/tiling/processing modes, queue IDs, buffer types, raw types, ISP memory IDs, parameter classes, binary input sources, SP and bootloader states, and stage types.

Important accelerator and per-frame data structures include `imgu_abi_acc_operation`, shading operation/config structs, stripe structs, input feeder config, DVS statistics config, OSYS formatter/scaler/frame/stripe config, BDS config, ANR config, AF/AE/AWB/AWB-FR wrappers, and the aggregate `imgu_abi_acc_param`. This aggregate combines driver-computed stripe/input-feeder data, many UAPI image-processing config structures, firmware-only DVS/BDS/OSYS layouts, and reserved space for blocks such as LACE and DPC.

Important SP/ISP pipeline structures include `imgu_abi_frame_sp_info`, `imgu_abi_buffer_sp`, frame plane variants, `imgu_abi_frame_sp`, `imgu_abi_frames_sp`, `imgu_abi_sp_stage`, `imgu_abi_blob_info`, `imgu_abi_binary_info`, and `imgu_abi_isp_stage`. These describe frame layout, queue or memory-backed buffers, stage capabilities, firmware blob sections, binary constraints, supported features, DMA channels, and ISP parameter memory initializers.

Important host-firmware coordination structures include `imgu_abi_ddr_address_map`, `imgu_abi_parameter_set_info`, `imgu_abi_sp_config`, `imgu_abi_sp_pipeline`, `imgu_abi_sp_group`, parameter/state config structs for iterator/ref/DVS/TNR3, queue descriptors in `imgu_abi_queues`, metadata/statistics descriptors, the generic `imgu_abi_buffer`, bootloader DMA commands, and `imgu_abi_sp_init_dmem_cfg`.

## Control Flow

There are no C functions in this header, but it models the firmware control flow. The host builds pipeline and stage descriptors, points SP stages at ISP binaries and parameter memory, queues buffers and events through host-to-SP queues, receives SP-to-host events, and shares per-frame parameter sets by CSS virtual addresses.

Firmware execution is represented by event macros such as buffer enqueued/dequeued, start/stop stream, MIPI buffers ready, raw buffer unlock, and stage enable/disable. Firmware completion and status are represented by event types such as output frame done, 3A stats done, DIS stats done, pipeline done, metadata done, firmware warning, and firmware assert.

Pipeline setup flows through `imgu_abi_sp_group`: global SP config, one `imgu_abi_sp_pipeline` per SP thread, and stage addresses. Each `imgu_abi_sp_stage` describes frame inputs/outputs, crop, DVS, UDS, firmware binary maps, and stage enable flags. Parameter updates flow through `imgu_abi_parameter_set_info` and `imgu_abi_ddr_address_map`, which identify memory blocks for ISP parameter classes and auxiliary tables such as obgrid.

## Dependencies

The header includes `include/uapi/intel-ipu3.h`, so it depends directly on all UAPI image-processing structs and constants. It also assumes Linux kernel macros and types are available in the including translation unit, including `u8`, `u16`, `u32`, `s32`, `BIT`, `DIV_ROUND_UP`, `max`, `__aligned`, and `__packed`.

It depends semantically on the IPU3 firmware binary format and on fixed hardware register maps. Many numeric constants are not self-describing outside this ABI and must match firmware compiled with the same contract.

## Integration Points

`ipu3-css-fw.h` and `ipu3-css-fw.c` depend on `imgu_abi_blob_info`, `imgu_abi_binary_info`, `imgu_abi_isp_param_segments`, `IMGU_ABI_FRAME_FORMAT_NUM`, `IMGU_ABI_PARAM_CLASS_*`, `IMGU_ABI_NUM_MEMORIES`, and `IMGU_ABI_MAX_BINARY_NAME` when parsing and validating firmware headers.

Runtime IPU3 CSS code uses the register macros to control power, reset, interrupts, SP/ISP execution, TLB invalidation, and stream-monitor diagnostics. Firmware loading code maps blob sections into DMA memory using the blob descriptors defined here.

Userspace-facing parameter structs from `intel-ipu3.h` are integrated into firmware-side aggregates. This creates a bridge from V4L2 metadata buffers to firmware accelerator parameters: userspace fills UAPI blocks, the driver transforms or embeds them into `imgu_abi_acc_param`, and the SP/ISP consumes that ABI layout.

## Risks

The file is highly layout-sensitive. Packed structs, explicit alignment, reserved arrays, fixed queue sizes, and hard-coded firmware memory offsets must remain synchronized with firmware. A source-level change that compiles cleanly can still break camera operation if it changes binary layout.

The extensive macro arithmetic for VMEM, FIFO, scaler, OSYS, and stripe dimensions is vulnerable to derived-size regressions. Changes to constants such as vector element counts, maximum frame width, or block dimensions propagate into buffer addresses and memory footprints.

The register and IRQ definitions are hardware-specific. Misusing register offsets or bit definitions can cause hangs, missed interrupts, DMA faults, or firmware state-machine failures. Because many structures carry CSS virtual addresses, invalid address-map construction can surface as firmware crashes rather than host-side compile failures.

There is a documentation risk from duplicated or overlapping concepts between UAPI parameter structures and ABI wrappers. For example, AE/AF/AWB appear in both user and firmware forms, but firmware wrappers add operation scheduling, stripe handling, or alignment differences that must not be conflated.

## Test/Build Signals

Build signals include successful compilation of IPU3 driver translation units that include this header, especially firmware loading and CSS pipeline setup code. Warnings about packed alignment, missing macro definitions, or enum size mismatches are meaningful because this file relies on exact layout.

Runtime signals include firmware loading without validation failures, successful SP/ISP boot, queues initializing, frame buffers moving through host-to-SP and SP-to-host queues, expected event types being received, valid 3A/statistics buffers, and no firmware warning/assert events. Hardware smoke tests should exercise start/stop streaming, output and viewfinder paths, 3A statistics, and parameter updates that touch accelerator, VMEM, DMEM, and obgrid regions.
