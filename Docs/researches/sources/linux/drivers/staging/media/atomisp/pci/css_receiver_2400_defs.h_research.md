# Research: sources/linux/drivers/staging/media/atomisp/pci/css_receiver_2400_defs.h

## Purpose
This register-definition header describes the CSS 2400 CSI-2 receiver and backend register layout, IRQ bit assignments, compression configuration fields, raw16/raw18 options, and backend streaming/reset fields.

## Important APIs/data structures
macros/register constants `_css_receiver_2400_defs_h_`, `CSS_RECEIVER_DATA_WIDTH`, `CSS_RECEIVER_RX_TRIG`, `CSS_RECEIVER_RF_WORD`, `CSS_RECEIVER_IMG_PROC_RF_ADDR`, `CSS_RECEIVER_CSI_RF_ADDR`, `CSS_RECEIVER_DATA_OUT`, `CSS_RECEIVER_CHN_NO`, `CSS_RECEIVER_DWORD_CNT`, `CSS_RECEIVER_FORMAT_TYP`, and 188 more

## Control flow
There is no executable flow. Receiver code indexes these macros when enabling ports, clearing IRQs, setting compression schemes, and programming backend/custom-pixel extraction registers.

## Dependencies
includes `"css_receiver_2400_common_defs.h"`; SP control/DMEM definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Integrates with CSI receiver, GP device input selector/switch, and input-system network programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
Every value is a hardware ABI constant. Off-by-one register indexes or bit positions can break CSI bring-up, hide line/frame/ECC errors, or corrupt raw data unpacking.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
