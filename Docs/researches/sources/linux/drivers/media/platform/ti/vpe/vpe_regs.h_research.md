# Research: sources/linux/drivers/media/platform/ti/vpe/vpe_regs.h

## Purpose

`vpe_regs.h` defines the TI VPE top-level, interrupt, clock/reset, format/range, chroma upsampler, and deinterlacer register offsets plus bit masks and shifts used by `vpe.c`. It is the hardware register contract for programming VPE processing blocks.

## Important APIs/Data Structures

- PID and sysconfig macros define how `vpe.c` identifies the VPE block and idle/standby modes.
- Interrupt macros define list-complete/notify bits, descriptor interrupts, DEI film-mode detection, DEI error, downsampler UV error, and interrupt EOI/status/enable/clear offsets.
- Clock/reset macros define VPEDMA and data-path clock enables plus VPDMA, data-path, and main reset fields.
- Format/path macros define `VPE_CLK_FORMAT_SELECT`, RGB output selection, downsampler/CSC source selection, DS bypass, color separate 4:2:2, and range-map controls.
- Upsampler register macros cover `VPE_US1_R*`, `VPE_US2_R*`, and `VPE_US3_R*` coefficient/mode fields.
- Deinterlacer macros cover frame size, bypass/progressive/field flush, MDT/EDI tuning, EDI LUTs, film-mode detection windows/control/status, and related masks.

## Control Flow

- `vpe_probe()` reads PID fields and toggles clock/reset fields using these constants.
- `set_dst_registers()` composes `VPE_CLK_FORMAT_SELECT` shadow values for RGB/YUV output routing, downsampler bypass, and CSC/scaler source selection.
- `set_us_coefficients()` and `set_cfg_modes()` write chroma upsampler coefficient and mode fields into shadow MMR blocks.
- `set_dei_regs()`, `set_dei_shadow_registers()`, and `config_edi_input_mode()` populate DEI shadow registers for bypass, field flush, frame size, EDI LUTs, and 3D/chroma deinterlacing mode.
- `enable_irqs()`, `disable_irqs()`, and `vpe_irq()` use interrupt definitions to enable, clear, and decode VPE/VPDMA completion and error events.

## Dependencies

- `vpe.c` includes this header together with `vpdma_priv.h`, `sc.h`, and `csc.h`.
- Bit definitions assume kernel `BIT()` and 32-bit MMIO register access.
- Register offsets are relative to the VPE top base mapped from the `vpe_top` platform resource.

## Integration Points

- VPDMA ADB header setup in `vpe.c` uses offsets such as `VPE_CLK_FORMAT_SELECT`, `VPE_US1_R0`, and `VPE_DEI_FRAME_SIZE` to upload shadow register blocks through configuration descriptors.
- IRQ constants are shared between VPE register handling and VPDMA list-complete handling for list 0.
- Scaler and CSC routing macros connect VPE top-level mux programming to the external scaler/CSC helper blocks.

## Risks

- Duplicate macro names appear for EDI LUT masks/shifts across R0/R1 and interpolation fields; this is intentional-looking reuse but can confuse maintenance.
- A wrong offset or mask silently misprograms hardware. There is no type safety around register fields.
- `VPE_MDT_SF_THRESHOLD` has multiple threshold masks with the same shift in this file, so any source use would need careful validation against the hardware manual.
- The header does not define all VPE subblock registers, only the subset used by `vpe.c`; adding features may require extending it consistently.

## Test/Build Signals

- Build signal: `vpe.c` should compile without undefined VPE register symbols.
- Probe signal: clock/reset and PID reads using these offsets should not fault and should return expected function values on compatible hardware.
- Runtime signal: successful scaling, CSC, deinterlacing, and IRQ completion validate the format, DEI, upsampler, and interrupt register definitions.
- Debug signal: `vpe_dump_regs()` should print meaningful values for the macros it dumps.
