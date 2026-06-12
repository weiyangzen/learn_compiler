# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_cn10k.c

## Purpose

This file contains CN10K-specific RVU support for LMTST map-table programming, programmable channel base calculation and hardware programming, CN10K NIX block initialization, and APR LMT throttle setup. It complements the generic RVU core with behavior that is absent or different on OcteonTX2-era hardware.

## Important APIs/Data Structures

- `rvu_mbox_handler_lmtst_tbl_setup()` handles mailbox requests to use local LMT regions, share a primary PF_FUNC LMT region, and update LMT map-table word1 options.
- `rvu_reset_lmt_map_tbl()` restores per-PFVF LMT table word0/word1 values saved during mailbox setup, typically during FLR.
- `rvu_set_channels_base()` reads NIX constants and computes CGX, LBK, SDP, and CPT channel bases, enabling `hw->cap.programmable_chans` when supported.
- `rvu_program_channels()` writes computed channel ranges to NIX, LBK, and RPM hardware.
- `rvu_nix_block_cn10k_init()` applies CN10K-specific NIX defaults for VWQE timing and RX/clock behavior.
- `rvu_apr_block_cn10k_init()` programs APR LMT throttling.
- Internal helpers `lmtst_map_table_ops()`, `rvu_get_lmtst_tbl_index()`, `rvu_get_lmtaddr()`, and `rvu_update_lmtaddr()` implement LMT map table access and SMMU IOVA-to-PA translation.

## Control Flow

- Generic RVU hardware setup calls `rvu_apr_block_cn10k_init()` on non-OcteonTX2 devices before block resource initialization.
- `rvu_set_channels_base()` runs during RVU setup. It discovers link counts and channel widths from NIX constants, sets legacy defaults first, and, when programmable channels are supported, computes contiguous LBK, SDP, CGX, and CPT bases with alignment constraints.
- After NIX/CGX/SDP setup, `rvu_program_channels()` programs NIX link configuration, each discovered LBK device's P2X/X2P channel ranges, and RPM LMAC link base/range registers.
- The LMT mailbox path optionally translates a caller-provided LMT IOVA through RVU SMMU registers, updates the PF_FUNC's LMT map entry, copies a primary PF_FUNC's LMT base for shared mode, and updates word1 flags for scheduled LMTST, early-completion disable, and line-prefetch disable.
- When LMT entries are modified, original word0/word1 values are saved in `struct rvu_pfvf` so `rvu_reset_lmt_map_tbl()` can restore them during FLR cleanup.

## Dependencies

- `rvu.h` supplies `struct rvu`, PF/VF helpers, resource lock, channel fields, and exported prototypes.
- `cgx.h` supplies `cgx_lmac_read()` and `cgx_lmac_write()` for RPM link-channel programming.
- `rvu_reg.h` supplies APR, RVU SMMU, NIX, LBK, and RPM register definitions and field masks.
- Linux PCI, ioremap, bitfield, mutex, and alignment helpers are used for device/register access and field programming.

## Integration Points

- `rvu.c` calls `rvu_set_channels_base()`, `rvu_program_channels()`, `rvu_reset_lmt_map_tbl()`, and `rvu_apr_block_cn10k_init()`.
- NIX setup code calls `rvu_nix_block_cn10k_init()` for CN10K NIX blocks.
- PF/VF drivers use `MBOX_MSG_LMTST_TBL_SETUP` to request local or shared LMT mapping behavior.
- RPM channel programming depends on register definitions from `rpm.h` and CGX/RPM low-level accessors.
- LBK channel programming discovers all LBK PCI devices and updates each mapped BAR0 instance.

## Risks

- `lmtst_map_table_ops()` maps the whole LMT table for each read/write and writes word1 enable/line fields on word0 updates; incorrect index calculation can affect another PF/VF's LMT mapping.
- LMT IOVA translation serializes on `rvu->rsrc_lock` and uses RVU SMMU request/response registers. Translation failures must not leave partial table changes.
- Original LMT values are saved only if the stored fields are zero. If zero is a valid original value, the restore logic uses the field as both value and sentinel, so repeated or zero-valued changes need careful review.
- Programmable channel allocation must fit CPT channels in 2048-4095; failures abort setup with `-EINVAL`.
- LBK programming iterates PCI devices and has an `err_put` path that releases only the current failed device; normal loop progression relies on `pci_get_device()` semantics.

## Test/Build Signals

- Build signal: prototypes in `rvu.h` must match the exported CN10K functions and mailbox handler name.
- Probe signal: CN10K RVU setup should compute channel bases, initialize APR/NIX settings, and program channels without `CPT channels could not fit` errors.
- Mailbox signal: LMTST table setup should succeed for valid local IOVA or shared base PF_FUNC requests and fail cleanly for null or untranslatable IOVAs.
- FLR signal: after a function reset, saved LMT base and word1 values should be restored and cleared from `struct rvu_pfvf`.
- Hardware signal: NIX, LBK, and RPM link channel ranges should be contiguous and aligned as computed by `rvu_set_channels_base()` when programmable channels are advertised.
