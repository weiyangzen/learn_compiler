# Research: sources/linux/drivers/gpu/drm/tegra/vic.h

## Purpose
This header defines VIC method IDs, register offsets, bitfield helpers, and firmware-header offsets used by the Tegra VIC engine driver.

## Important APIs/Data Structures
- `VIC_SET_FCE_UCODE_SIZE` and `VIC_SET_FCE_UCODE_OFFSET` are Falcon method IDs used to tell old firmware where FCE microcode lives.
- `VIC_THI_STREAMID0`, `VIC_THI_STREAMID1`, and `VIC_TFBIF_TRANSCFG` define stream-ID and transaction-configuration registers.
- `CG_IDLE_CG_DLY_CNT()`, `CG_IDLE_CG_EN`, and `CG_WAKEUP_DLY_CNT()` encode VIC clock-gating configuration.
- `TRANSCFG_ATT()` and `TRANSCFG_SID_*` encode stream-ID source selection.
- `VIC_UCODE_FCE_HEADER_OFFSET`, `VIC_UCODE_FCE_DATA_OFFSET`, and `FCE_UCODE_SIZE_OFFSET` define firmware-header fields read by `vic.c`.

## Control Flow
The header has no executable control flow. `vic.c` uses these constants during engine boot and firmware parsing: it configures stream IDs, writes clock-gating registers, reads FCE offsets from firmware memory, and sends Falcon methods for older firmware.

## Dependencies
It depends only on preprocessor constants and integer expressions. The consuming code supplies MMIO access, firmware memory, and Falcon method execution.

## Integration Points
This header is the register/firmware contract between the VIC driver and hardware/Falcon firmware. It is included by `vic.c` and must stay synchronized with the firmware layout checks in `vic_boot()` and `vic_load_firmware()`.

## Risks
Wrong firmware offsets can make the driver read bogus FCE metadata and program invalid Falcon methods. Wrong stream-ID or transaction-configuration fields can break IOMMU isolation or firmware loading. Clock-gating values affect power and wake latency, so field definitions must match the hardware generation assumptions in `vic.c`.

## Test/Build Signals
Build signals are successful compilation of `vic.c` with these macros. Runtime signals include correct firmware boot on old and new firmware images, working stream-ID isolation on supported SoCs, and stable VIC operation with clock gating enabled.
