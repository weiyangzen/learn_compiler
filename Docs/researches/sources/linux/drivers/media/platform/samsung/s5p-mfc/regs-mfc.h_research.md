# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/regs-mfc.h

## Purpose
`regs-mfc.h` is the base register and constant catalog for the original MFC v5.1/FIMV interface. It defines legacy command registers, memory-controller registers, shared memory offsets, decoder/encoder register offsets, codec IDs, command IDs, decode status bits, buffer sizes, alignment requirements, error codes, firmware sizing, and v5 variant identity.

## Important APIs/Data Structures
Important macros include `S5P_FIMV_HOST2RISC_*`, `S5P_FIMV_RISC2HOST_*`, `S5P_FIMV_SW_RESET`, memory-bank base registers, decode/display status masks, codec IDs (`S5P_FIMV_CODEC_*`), channel commands (`S5P_FIMV_CH_*`), H2R/R2H command values, error-code masks, shared-memory offsets such as `S5P_FIMV_SHARED_CROP_INFO_*`, allocation constants (`FIRMWARE_ALIGN`, `MFC_H264_CTX_BUF_SIZE`, `DESC_BUF_SIZE`, `SHARED_BUF_SIZE`), `DEF_CPB_SIZE`, `MAX_CPB_SIZE`, `MAX_FW_SIZE`, `MFC_VERSION`, and `MFC_NUM_PORTS`.

## Control Flow
There is no executable control flow. `s5p_mfc_cmd_v5.c` polls and writes the H2R command/argument registers from this header, while `s5p_mfc_ctrl.c` uses legacy reset and memory-controller offsets when `IS_MFCV6_PLUS(dev)` is false.

## Dependencies
The header includes `<linux/kernel.h>` and `<linux/sizes.h>`. It is pulled into `s5p_mfc_common.h`, so its constants are visible to the whole driver.

## Integration Points
It integrates with v5 command handling, v5 operation code, v5 variant data in `s5p_mfc.c`, decode interrupt processing in `s5p_mfc.c`, and shared crop/timestamp metadata paths in `s5p_mfc_dec.c` and operation callbacks.

## Risks
Because the base header is globally included, accidental use of v5 offsets on v6-plus hardware is a risk; the driver mitigates that through version checks and operation tables. Dummy compatibility definitions set some v6-only names to `-1`, so misuse can produce invalid MMIO accesses if not guarded. Buffer size and offset constants are hardware contracts and are not self-validating.

## Test/Build Signals
Build signals include successful v5 command and operation compilation. Runtime signals are successful `s5p-mfc.fw` load, correct two-port memory programming, open/close instance responses, header parsing, frame decode/encode interrupts, and absence of legacy reset or MC-status timeouts.
