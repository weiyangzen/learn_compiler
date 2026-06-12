# Research: sources/linux/drivers/ufs/host/ufs-mediatek-sip.h

## Purpose
This header defines the MediaTek secure monitor call interface used by the UFS host driver for operations that firmware owns, such as power control, device reset, crypto enable, SRAM power, VCC selection, MPHY backup/restore, and MTCMOS control.

## Important APIs/Data Structures
`MTK_SIP_UFS_CONTROL` is the base SiP command. Bit commands such as `UFS_MTK_SIP_VA09_PWR_CTRL`, `UFS_MTK_SIP_DEVICE_RESET`, `UFS_MTK_SIP_CRYPTO_CTRL`, and `UFS_MTK_SIP_MTCMOS_CTRL` select sub-operations. `struct ufs_mtk_smc_arg` packages the command, result pointer, and arguments. Convenience macros such as `ufs_mtk_crypto_ctrl()`, `ufs_mtk_device_reset_ctrl()`, and `ufs_mtk_mphy_ctrl()` wrap `arm_smccc_smc()`.

## Control Flow
The inline `_ufs_mtk_smc()` issues one SMC using `MTK_SIP_UFS_CONTROL` and the packaged subcommand/arguments. The public macros build a compound literal argument structure and call the inline wrapper.

## Dependencies
It depends on MediaTek SiP command definitions and ARM SMCCC support. Callers must provide a valid `struct arm_smccc_res` lvalue for result-bearing macros.

## Integration Points
`ufs-mediatek.c` uses this interface for VA09, device reset, crypto, ref-clock notifications, SRAM power, VCC numbering, device power, MPHY backup/restore, and RTFF MTCMOS operations. The header is the boundary between Linux driver code and secure firmware.

## Risks
SMC ABI mismatches are runtime-only failures. Most macros do not interpret return values; callers must inspect `res.a0` or other result fields where relevant. Firmware availability and argument order are critical.

## Test/Build Signals
Build requires ARM SMCCC and MediaTek SiP headers. Runtime signals include successful crypto enable, reset toggling, VCC-number retrieval, and suspend/resume firmware calls returning expected result fields.
