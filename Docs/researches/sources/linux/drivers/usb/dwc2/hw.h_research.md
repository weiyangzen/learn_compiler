# Research: sources/linux/drivers/usb/dwc2/hw.h

## Purpose

`hw.h` is the DWC2 hardware register and bitfield definition header. It provides symbolic offsets, masks, shifts, limits, and helper macros for the DesignWare HS OTG core register map across global, device, host, power/clock, FIFO, and DMA descriptor areas.

The file contains no executable control flow beyond macros and a packed DMA descriptor definition, but it is foundational for all DWC2 register programming. The host interrupt, queue, parameter, platform, gadget, and core code depend on these names to encode hardware behavior.

## Important APIs and Data Structures

- `HSOTG_REG(x)` maps a literal offset into the DWC2 register namespace.
- Global registers include `GOTGCTL`, `GOTGINT`, `GAHBCFG`, `GUSBCFG`, `GRSTCTL`, `GINTSTS`, `GINTMSK`, `GRXSTSR`, `GRXSTSP`, `GRXFSIZ`, `GNPTXFSIZ`, `GNPTXSTS`, `GSNPSID`, and `GHWCFG1` through `GHWCFG4`.
- Device-mode registers include `DCFG`, `DCTL`, `DSTS`, `DIEPMSK`, `DOEPMSK`, `DAINT`, endpoint control/interrupt/transfer-size/DMA registers, endpoint FIFO aliases, and device DMA descriptor status fields.
- Host-mode registers include `HCFG`, `HFIR`, `HFNUM`, `HPTXSTS`, `HAINT`, `HAINTMSK`, `HPRT0`, per-channel `HCCHAR`, `HCSPLT`, `HCINT`, `HCINTMSK`, `HCTSIZ`, `HCDMA`, `HCDMAB`, and `HCFIFO`.
- `struct dwc2_dma_desc` is the shared two-word packed descriptor used by host and gadget descriptor-DMA modes, with `status` and `buf` fields.
- DMA status macros include `HOST_DMA_*`, `DEV_DMA_*`, `MAX_DMA_DESC_NUM_GENERIC`, and `MAX_DMA_DESC_NUM_HS_ISOC`.

## Control Flow

There is no runtime control flow in this header. Its definitions shape control flow in users by making register fields readable and writeable. For example, host interrupt code decodes `HCINTMSK_*` bits, parameter detection decodes `GHWCFG*` fields, platform code checks `GSNPSID`, and power-management paths use `PCGCTL`, `GPWRDN`, and `GOTGCTL` fields.

The header organizes the register map by functional area: global registers and capability registers first, then FIFO sizing, device-mode registers, host-mode registers, and DMA descriptor definitions. Register families are expressed as macros with endpoint/channel indices where the hardware repeats blocks.

## Dependencies

`hw.h` assumes Linux bit helpers such as `BIT()` and `GENMASK()` are available through including translation units. It is not standalone in the C-library sense; consumers include it through DWC2 local headers such as `core.h`.

The constants must agree with the Synopsys DWC2 hardware specification and with all C code that programs the controller. Mismatched masks, shifts, or offsets directly affect register I/O in `hcd_intr.c`, `hcd_queue.c`, `params.c`, `platform.c`, and related DWC2 files.

## Integration Points

Parameter detection in `params.c` reads `GHWCFG1` through `GHWCFG4`, `GRXFSIZ`, `GNPTXFSIZ`, `HPTXFSIZ`, and `DPTXFSIZN()` using this header. Host interrupt handling in `hcd_intr.c` uses host interrupt and transfer-size bitfields extensively. Platform probe uses `GSNPSID` and ID masks to validate the core. Power management and low-power mode code use `GOTGCTL`, `GUSBCFG`, `PCGCTL`, `PCGCCTL1`, and STM32-specific `GGPIO_*` definitions.

Build integration is transitive: the DWC2 driver objects require this header through local core/HCD headers rather than as a separate build unit.

## Risks

- Any offset or bitfield error can cause silent hardware misconfiguration, data loss, interrupt storms, or impossible-to-debug enumeration failures.
- Several fields have overlapping meanings depending on IN vs OUT endpoint, host vs device mode, or descriptor-DMA vs slave mode. Consumers must use the correct semantic context.
- Macros with indexed offsets assume endpoint/channel indices are already validated.
- The header encodes hardware revision capability bits used by `params.c`; incorrect constants can enable unsupported features such as hibernation, descriptor DMA, LPM, or eUSB2 disconnect.

## Test and Build Signals

The primary build signal is successful compilation of all DWC2 objects that consume these macros. Runtime signals include correct core ID detection, sane hardware parameter dumps, successful host and gadget enumeration, stable interrupt decoding, and correct DMA descriptor operation.

Focused validation should exercise both host and device paths because this header covers both. Tests that toggle low-power modes, descriptor DMA, FIFO sizing, and split transactions indirectly validate high-risk register definitions.
