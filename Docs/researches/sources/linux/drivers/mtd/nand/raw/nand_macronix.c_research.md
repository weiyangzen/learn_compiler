# Research: sources/linux/drivers/mtd/nand/raw/nand_macronix.c

## Purpose

`nand_macronix.c` implements Macronix-specific raw NAND manufacturer hooks. It augments generic ONFI discovery with Macronix read-retry support, randomizer OTP enablement, broken timing feature fixups, block protection, deep power-down suspend/resume behavior, SLC bad-block-marker placement, and OTP user-protection-region access for selected MX30LF* parts.

## Important APIs/Data Structures

- `struct nand_onfi_vendor_macronix` maps the vendor ONFI bytes used to detect reliability functions.
- `macronix_nand_init()` is exported through `macronix_nand_manuf_ops.init`.
- `macronix_nand_onfi_init()` enables read retry and optional randomizer feature support based on ONFI vendor data and the `mxic,enable-randomizer-otp` device-tree property.
- `mxic_nand_lock()` and `mxic_nand_unlock()` implement whole-chip block protection through feature address `0xA0`.
- `mxic_nand_suspend()` and `mxic_nand_resume()` use the Macronix deep power-down command `0xB9`.
- OTP callbacks installed into `mtd_info` include `macronix_30lfxg18ac_get_otp_info()`, `macronix_30lfxg18ac_read_otp()`, `macronix_30lfxg18ac_write_otp()`, and `macronix_30lfxg18ac_lock_otp()`.

## Control Flow

During manufacturer initialization, SLC devices get first- and second-page bad-block-marker options. The init routine then clears falsely advertised timing SET/GET support on known AC-series model names, processes ONFI vendor data, probes block-protection support, installs deep power-down callbacks for selected AD-series models, and registers OTP callbacks for selected MX30LFxG18AC models.

Read retry is enabled by setting `chip->read_retries` and `chip->ops.setup_read_retry`, with SET/GET FEATURES bitmaps updated if the chip supports them. Randomizer setup reads feature address `0xB0`, enters a Macronix randomizer programming mode, programs a byte to page zero to persist OTP bits, rereads the feature, and exits to a runtime mode. Block protection support first marks GET FEATURES as available, checks that the protection register reads as all-locked at power-on, and only then installs lock/unlock callbacks.

The OTP path selects target zero, enables OTP mode through feature address `0x90`, maps logical OTP offsets onto physical pages starting at page two, performs page read or program operations in chunks, disables OTP mode, and deselects the target.

## Dependencies

The file depends on raw NAND internals, ONFI feature helpers, device-tree property reading, model-name matching, kernel sleep/delay helpers, and MTD OTP callback fields. It uses core helpers such as `nand_set_features()`, `nand_get_features()`, `nand_prog_page_op()`, `nand_read_page_op()`, `nand_select_target()`, `nand_deselect_target()`, `nand_has_exec_op()`, and `nand_exec_op()`.

## Integration Points

The generic manufacturer table wires `macronix_nand_manuf_ops` into raw NAND detection. Controller drivers do not call this file directly; they expose enough SET/GET FEATURES and operation support for these hooks to work. MTD user-protection APIs integrate through the `_get_user_prot_info`, `_read_user_prot_reg`, `_write_user_prot_reg`, and `_lock_user_prot_reg` function pointers assigned in `mtd_info`.

## Risks

Randomizer OTP programming is deliberately persistent and is guarded by both a device-tree opt-in and `NAND_NO_SUBPAGE_WRITE`, but a wrong model or property could change flash behavior permanently. Block-protection probing assumes target zero and a specific all-locked power-on value. The OTP implementation always reports unlocked because the chip lacks a reliable lock-status readback, so callers must not treat the reported lock state as hardware proof. Suspend/resume sends the same power-down command to wake the chip by toggling chip select, which relies on controller behavior described in comments.

## Test/Build Signals

Build signals include successful compilation of `macronix_nand_manuf_ops` and all OTP callbacks. Runtime signals include `"Macronix NAND randomizer enabled"` or `"Macronix NAND randomizer failed"` logs when the opt-in property is used, successful MTD lock/unlock operations on supported block-protection parts, working suspend/resume on MX30UF*AD parts, and correct OTP read/write byte counts on supported MX30LF*G18AC devices.
