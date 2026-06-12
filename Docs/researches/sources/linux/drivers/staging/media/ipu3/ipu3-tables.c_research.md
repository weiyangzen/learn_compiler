# Research: sources/linux/drivers/staging/media/ipu3/ipu3-tables.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c6df5009774d_0001: lines 1-8066
- chunk_5ab5fdfdb613_0002: lines 8067-9609

## Synthesized Findings

### chunk_c6df5009774d_0001 lines 1-8066

# Chunk Research: chunk_c6df5009774d_0001

Source: `sources/linux/drivers/staging/media/ipu3/ipu3-tables.c`  
Line range: 1-8066

## Scope

This chunk is the beginning of the Intel IPU3 CSS tables source. It contains file metadata, one local macro, and the first large portion of the exported Bayer downscaler configuration table:

- SPDX and Intel copyright lines.
- `#include "ipu3-tables.h"`, which provides the table declarations, BDS constants, and ABI structure definitions through `ipu3-abi.h`.
- `#define X 0`, a "don't care" placeholder macro. It is defined here but not used inside this line range.
- Start of `const struct imgu_css_bds_config imgu_css_bds_configs[IMGU_BDS_CONFIG_LEN]`.
- Complete BDS table entries for scale factors `32 / (32 + 0)` through `32 / (32 + 85)`.
- Start of the `32 / (32 + 86)` BDS table entry, including the complete horizontal phase arrays and the first nine odd horizontal phase records before the chunk ends.

The chunk has no functions, branches, loops, or runtime code of its own. Its behavior is entirely the immutable data it contributes to the BDS lookup table.

## APIs And Data Surface

The public symbol defined in this chunk is:

- `imgu_css_bds_configs[IMGU_BDS_CONFIG_LEN]`: an exported `const struct imgu_css_bds_config` array declared in `ipu3-tables.h`.

`struct imgu_css_bds_config` is a driver-local convenience wrapper around packed firmware ABI structures:

- `hor_phase_arr`: horizontal BDS filter coefficients as `struct imgu_abi_bds_phase_arr`.
- `ver_phase_arr`: vertical BDS filter coefficients as `struct imgu_abi_bds_phase_arr`.
- `ptrn_arr`: sample/drop pattern as `struct imgu_abi_bds_ptrn_arr`.
- `sample_patrn_length`: pattern length copied into horizontal and vertical BDS control bitfields.
- `hor_ds_en`: horizontal downscale enable flag.
- `ver_ds_en`: vertical downscale enable flag.

The header fixes the table length at `IMGU_BDS_CONFIG_LEN == 97`, with `IMGU_BDS_GRANULARITY == 32` and `IMGU_BDS_MIN_SF_INV == 32`. Runtime code indexes the table with `bds_ds - IMGU_BDS_MIN_SF_INV`, where `bds_ds` is the integer inverse scale factor calculated from the effective and BDS rectangle heights. Therefore entry `n` corresponds to scale factor `32 / (32 + n)`.

## Table Format

Each complete BDS entry in this chunk follows the same initializer shape:

```c
{
	/* Scale factor 32 / (32 + n) = ... */
	.hor_phase_arr = {
		.even = { ... },
		.odd = { ... } },
	.ver_phase_arr = {
		.even = { ... },
		.odd = { ... } },
	.ptrn_arr = { { ... } },
	.sample_patrn_length = ...,
	.hor_ds_en = ...,
	.ver_ds_en = ...
}
```

The phase arrays are arrays of packed `struct imgu_abi_bds_phase_entry` records. Each visible record initializes seven fields:

- `coeff_min2`
- `coeff_min1`
- `coeff_0`
- `nf`
- `coeff_pls1`
- `coeff_pls2`
- `coeff_pls3`

The packed ABI entry also has an eighth `reserved` byte. Because the initializers provide seven values, the reserved byte is zero-filled by C aggregate initialization.

The first table entry, scale factor `1.0`, disables downscaling with `.hor_ds_en = 0` and `.ver_ds_en = 0`, uses one repeated neutral phase record, and has `.sample_patrn_length = 2`. All complete entries after that in this chunk enable both horizontal and vertical downscaling.

Most entries duplicate the horizontal phase arrays into the vertical phase arrays. The copied data lets the later parameter setup code assign horizontal and vertical BDS firmware blocks independently while using the same filter kernel for symmetric scaling factors.

## Control Flow

There is no local control flow in this chunk, but the data participates in runtime parameter setup in `ipu3-css-params.c`.

Runtime flow visible from dependent code:

1. The CSS parameter builder computes `bds_ds` from `css_pipe->rect[IPU3_CSS_RECT_EFFECTIVE].height * IMGU_BDS_GRANULARITY / css_pipe->rect[IPU3_CSS_RECT_BDS].height`.
2. It rejects values below `IMGU_BDS_MIN_SF_INV` or outside `ARRAY_SIZE(imgu_css_bds_configs)`.
3. It selects `cfg_bds = &imgu_css_bds_configs[bds_ds - IMGU_BDS_MIN_SF_INV]`.
4. It copies `cfg_bds->sample_patrn_length` and `cfg_bds->hor_ds_en` into `acc->bds.hor.hor_ctrl0`.
5. It copies `cfg_bds->ptrn_arr` and `cfg_bds->hor_phase_arr` into the horizontal BDS firmware parameter block.
6. It copies the same pattern length, `cfg_bds->ver_ds_en`, `cfg_bds->ptrn_arr`, and `cfg_bds->ver_phase_arr` into the vertical BDS firmware parameter block.
7. It calls per-stripe BDS setup and then sets `acc->bds.enabled = cfg_bds->hor_ds_en || cfg_bds->ver_ds_en`.

The table data therefore controls whether the BDS stage is enabled and provides the exact sample pattern and phase coefficients loaded into the packed ABI parameter buffer.

## State Represented

This chunk represents immutable hardware tuning state for the IPU3 Bayer downscaler:

- Complete scale-factor entries from `32/32` down to `32/117`.
- A partial entry for `32/118`.
- Horizontal and vertical polyphase coefficient tables for even and odd phases.
- Sample/drop patterns encoded as up to eight 32-bit words, matching `IMGU_ABI_BDS_SAMPLE_PATTERN_ARRAY_SIZE`.
- Pattern lengths ranging from very short repeating patterns to long patterns in the 200+ range. The largest complete pattern length visible is `234` for scale factor `32 / (32 + 85)`.
- Enable flags that distinguish the pass-through `1.0` entry from downscaling entries.

Several entries use fewer than the ABI maximum of 32 phase records per even or odd array. Missing phase records are zero-filled by aggregate initialization. Entries with more complex fractional scale factors tend to use many more phase records and longer sample patterns.

## Dependencies

Direct dependencies:

- `ipu3-tables.h` declares `imgu_css_bds_configs`, defines `IMGU_BDS_CONFIG_LEN`, `IMGU_BDS_GRANULARITY`, and `IMGU_BDS_MIN_SF_INV`, and defines `struct imgu_css_bds_config`.
- `ipu3-abi.h`, included by `ipu3-tables.h`, defines the packed BDS ABI structures copied into firmware parameter buffers:
  - `struct imgu_abi_bds_ptrn_arr`
  - `struct imgu_abi_bds_phase_entry`
  - `struct imgu_abi_bds_phase_arr`
  - horizontal and vertical BDS control/parameter structures
- `ipu3-css-params.c` consumes this table when building `acc->bds`.
- CSS rectangle state, especially `IPU3_CSS_RECT_EFFECTIVE` and `IPU3_CSS_RECT_BDS`, determines which table entry is selected at runtime.

The chunk is also coupled to C aggregate initialization semantics: zero-fill of omitted phase entries and reserved fields is part of the represented state.

## Risks And Fragility

- The array length contract is strict. `IMGU_BDS_CONFIG_LEN` is `97`, and consumers index by inverse scale factor offset. Missing, reordered, or extra entries would silently map scale factors to the wrong hardware coefficients.
- The line range ends inside the entry for scale factor `32 / (32 + 86)`. Any analysis of this chunk alone cannot validate that entry's vertical arrays, pattern, length, enable flags, or closing braces.
- The table is dense numeric hardware data with no local validation. Compiler type checks confirm field widths only indirectly; semantic errors in coefficients or patterns would likely appear as image quality or hardware pipeline failures.
- Coefficients are stored in signed 8-bit ABI fields. Values in this chunk fit that shape, but accidental edits outside the `s8` range would truncate or warn depending on compiler settings.
- `sample_patrn_length` is later copied into 9-bit packed bitfields. Visible lengths fit, but future edits must stay within the ABI's 9-bit capacity.
- Many initializers rely on omitted array elements being zero. A mechanical rewrite that expands or reshapes the arrays could change firmware-visible reserved or unused phases.
- The `X` macro is defined here but only used later in the file. Within this chunk it is dead-looking context; deleting it based on this chunk alone would break later default-table initializers.

## Unresolved Cross-Chunk References

- The `imgu_css_bds_configs` initializer continues after line 8066. The final 11 BDS entries and the end of the partial `32 / (32 + 86)` entry are outside this chunk.
- The scale-factor-86 entry is incomplete in this range: `.ver_phase_arr`, `.ptrn_arr`, `.sample_patrn_length`, `.hor_ds_en`, `.ver_ds_en`, and the entry terminator are not visible.
- Later constants in `ipu3-tables.c`, including scaler downscale coefficient tables, GDC LUTs, XNR3 defaults, and many IPU3 UAPI default parameter blocks, are not part of this chunk.
- The actual users of `imgu_css_bds_configs` are in `ipu3-css-params.c`, outside the chunk. This report uses those references only to explain the visible table's runtime role.


### chunk_5ab5fdfdb613_0002 lines 8067-9609

# Chunk Research: chunk_5ab5fdfdb613_0002

Source: `sources/linux/drivers/staging/media/ipu3/ipu3-tables.c`
Line range: 8067-9609

## Scope Notes

This chunk starts inside the `imgu_css_bds_configs[]` initializer and ends at the close of `imgu_css_awb_defaults`. It covers the tail of the BDS downscaler factor table, scaler FIR coefficient tables, the GDC LUT, XNR3 VMEM defaults, and many ISP/default ACC parameter objects consumed by IPU3 CSS parameter setup. It does not include the start of `imgu_css_bds_configs[]`, the top-level include and `X` macro definition except as cross-chunk context, or any later objects after line 9609.

## APIs and Data Objects

- Tail of `const struct imgu_css_bds_config imgu_css_bds_configs[IMGU_BDS_CONFIG_LEN]`: this chunk contains the end of the scale factor 32/(32+86) entry and full entries for factors 87 through 96, then closes the 97-entry BDS table at line 9016.
- `const s32 imgu_css_downscale_4taps[IMGU_SCALER_DOWNSCALE_4TAPS_LEN]`: 128 fixed-point luma scaler FIR coefficients, each expressed as `IMGU_SCALER_FP * <double literal>`.
- `const s32 imgu_css_downscale_2taps[IMGU_SCALER_DOWNSCALE_2TAPS_LEN]`: 64 fixed-point chroma scaler FIR coefficients.
- `const s16 imgu_css_gdc_lut[4][256]`: four 256-entry geometric distortion correction LUT rows loaded into GDC hardware registers.
- `const struct imgu_css_xnr3_vmem_defaults imgu_css_xnr3_vmem_defaults`: 16-entry XNR3 VMEM default arrays `x`, `a`, `b`, and `c`.
- Default UAPI/ABI parameter objects: `imgu_css_bnr_defaults`, `imgu_css_dm_defaults`, `imgu_css_ccm_defaults`, `imgu_css_gamma_lut`, `imgu_css_csc_defaults`, `imgu_css_cds_defaults`, `imgu_css_shd_defaults`, `imgu_css_iefd_defaults`, `imgu_css_yds_defaults`, `imgu_css_chnr_defaults`, `imgu_css_y_ee_nr_defaults`, `imgu_css_tcc_gain_pcwl_lut`, `imgu_css_tcc_r_sqr_lut`, `imgu_css_anr_defaults`, `imgu_css_awb_fr_defaults`, `imgu_css_ae_grid_defaults`, `imgu_css_ae_ccm_defaults`, `imgu_css_af_defaults`, and `imgu_css_awb_defaults`.
- All objects in this chunk have external linkage and are declared in `ipu3-tables.h`, except the enclosing context for the already-open BDS initializer is defined earlier in this same source file.

## Control Flow and Use Sites

There is no executable control flow in this chunk. The behavior is data-driven:

- BDS entries encode horizontal and vertical phase arrays, packed sample patterns, pattern lengths, and `hor_ds_en`/`ver_ds_en` enable flags for heavy downscaling ratios. The visible entries all set both downscale enable flags to `1`.
- The last BDS entry, scale factor 32/(32+96) = 0.25, is the most compact visible entry: one even phase, one odd phase, `ptrn_arr = 0x9`, and `sample_patrn_length = 8`.
- `imgu_css_downscale_4taps` and `imgu_css_downscale_2taps` are consumed by scaler setup code in `ipu3-css-params.c`. The luma path passes the 4-tap table with `IMGU_SCALER_TAPS_Y`; the chroma path passes the 2-tap table with `IMGU_SCALER_TAPS_UV`.
- `imgu_css_gdc_lut` is loaded directly by `ipu3-css.c` during GDC initialization. Each index combines row 0/1 into one 32-bit write and row 2/3 into the next 32-bit write, masking each signed 16-bit entry with `IMGU_GDC_LUT_MASK`.
- Most remaining objects are fallback defaults in `ipu3-css-params.c`: if userspace has not supplied a given parameter block and no old ACC block is available, the driver copies these constants into the CSS/ACC parameter buffer.
- Some defaults are reused for multiple pipeline slots. For example `imgu_css_yds_defaults` feeds `yds_c0`, `yds`, and `yds2`; `imgu_css_chnr_defaults` feeds both `chnr_c0` and `chnr`.
- `imgu_css_tcc_gain_pcwl_lut` and `imgu_css_tcc_r_sqr_lut` are copied into the static part of the TCC configuration together.
- `imgu_css_af_defaults` is not copied as a whole at its visible use site; `filter_config` and `grid_cfg` are copied into `acc->af.config`.

## State and Configuration Semantics

- The chunk is immutable global state: every object is `const`, shared process-wide, and does not maintain runtime state.
- The local `X` values visible in many initializers are macro-expanded don't-care zeros. That macro is defined near the top of the file outside this chunk as `#define X 0`.
- BDS phase records are positional ABI data. They rely on struct layout from `struct imgu_abi_bds_phase_arr`, `struct imgu_abi_bds_ptrn_arr`, and `struct imgu_css_bds_config`.
- The scaler FIR coefficient arrays store compile-time floating-point expressions converted to `s32`. Because `IMGU_SCALER_FP` is `BIT(31)`, the expressions depend on compile-time arithmetic and conversion to signed 32-bit values.
- The GDC table values are within the documented hardware range masked by `IMGU_GDC_LUT_MASK` before register writes. Negative entries are intentionally represented as signed values, then encoded by masking.
- XNR3 defaults contain LUT-like segments for threshold or curve state. `ipu3-css-params.c` indexes them modulo `IMGU_XNR3_VMEM_LUT_LEN` when filling VMEM.
- BNR defaults include white-balance gains, thresholds, optical center, LUT, bad-pixel control, and denoise-detect control. A later setup path overwrites `acc->bnr.column_size` with the current TNR frame width after copying these defaults.
- Color processing defaults include CCM and CSC 3x4 matrices, gamma correction LUT values ending at 8191, and CDS settings with CSC enabled.
- SHD defaults enable shading correction with a 73x55 grid, 2^7 block dimensions, zero starts, gain factor zero, and black-level components at zero.
- IEFd, CHNR, Y EE NR, TCC, and ANR defaults carry many tuned constants for image enhancement/noise reduction. These are ABI/UAPI structures rather than code-level algorithms in this file.
- AWB/AWB_FR/AE/AF defaults configure 16x16 statistics grids. AWB_FR and AF use `x_start = 10` and `y_start = 2 | IPU3_UAPI_GRID_Y_START_EN`, while AWB and AE start at zero.

## Dependencies

- `ipu3-tables.h` provides `IMGU_BDS_CONFIG_LEN`, scaler table lengths, `IMGU_SCALER_FP`, XNR3/GDC lengths, `struct imgu_css_bds_config`, `struct imgu_css_xnr3_vmem_defaults`, and extern declarations for every object in this chunk.
- `ipu3-abi.h` provides ABI-side structs used by BDS and ANR, GDC register constants and mask, scaler constants, and ACC buffer layout types that include the UAPI structs.
- `include/uapi/intel-ipu3.h` provides the UAPI structures and constants used by most default objects, including BNR, DM, CCM, gamma, CSC, CDS, SHD, IEFd, YDS, CHNR, Y EE NR, TCC, ANR transform/stitch, AWB_FR, AE, AF, and AWB.
- `ipu3-css-params.c` is the main consumer for scaler coefficients and default ACC objects. It selects user-provided values, old values, or these defaults according to per-block `use->...` flags.
- `ipu3-css.c` consumes `imgu_css_gdc_lut` for direct hardware initialization at `IMGU_REG_GDC_LUT_BASE`.
- The constants depend on kernel integer typedefs such as `s16`, `s32`, `u8`, and `u16`, plus `BIT()` from `<linux/bitops.h>`.

## Risks and Edge Cases

- The chunk starts in the middle of the scale factor 86 BDS entry. Its `hor_phase_arr` opening and part of the odd phase list are outside this range, so the visible first lines cannot be interpreted as a standalone declaration.
- The BDS table is large, positional, and manually initialized. Adding or deleting an entry must preserve `IMGU_BDS_CONFIG_LEN == 97`, the scale-factor order, and each nested phase/pattern array's implicit dimensions.
- The visible BDS entries for scale factors 87 through 96 mostly duplicate horizontal and vertical phase arrays. If translated or regenerated, asymmetry should be treated as intentional only after checking the complete table generation source or adjacent chunks.
- The 4-tap and 2-tap scaler arrays rely on floating-point constants in kernel C initializers. Porting to an environment that rejects floating point during build, changes constant-folding behavior, or treats `BIT(31)` differently can change or break these tables.
- `IMGU_SCALER_FP` equals bit 31, which does not fit as a positive signed 32-bit value. The table stores products in `s32`, so exact conversion behavior is sensitive and should be preserved as the original kernel code expects.
- `imgu_css_gdc_lut` has four rows of 256 values, but the declaration in this chunk uses literal `[4][256]` rather than header macros. The extern uses `IMGU_GDC_LUT_UNIT` and `IMGU_GDC_LUT_LEN`; those must remain consistent.
- Many initializer fields use positional form rather than named designators. This is fragile against UAPI/ABI struct layout changes, especially for `imgu_css_dm_defaults`, matrix structs, CDS, YDS, and AE CCM.
- `X` is a don't-care zero marker, not a variable. Automated analysis that treats it as unresolved will overstate missing dependencies.
- Several defaults contain enable bits mixed into scalar values, such as AWB RGBS threshold flags and SHD black-level NF shift. These require the associated UAPI bit definitions to interpret correctly.
- Statistics grid defaults must satisfy documented UAPI ranges and hardware cell limits. The visible 16x16 grids and SHD 73x55 grid depend on downstream slicing/operation generation code outside this chunk.
- TCC gain PCWL LUT is a large plateaued symmetric table. The UAPI constant reports 258 entries, and the initializer must match that exact count.
- `imgu_css_anr_defaults` initializes an ABI wrapper structure but only visibly sets `.transform` and `.stitch`; other `imgu_abi_anr_config` members are zero-initialized. That zero state is part of the default contract.

## Unresolved Cross-Chunk References

- The beginning of `imgu_css_bds_configs[]` and the first part of the scale factor 86 initializer are before line 8067.
- The declaration of `X` and the file-level include context are before this chunk.
- Struct layout and field meanings for all UAPI/ABI types are outside this source chunk in `ipu3-tables.h`, `ipu3-abi.h`, and `include/uapi/intel-ipu3.h`.
- The table consumers in `ipu3-css-params.c` and `ipu3-css.c` are outside this chunk. This report infers runtime behavior from those use sites, not from executable code inside `ipu3-tables.c`.
- The source or generator for these numeric tables is not visible here. The chunk gives tuned constants but no derivation for BDS phase values, scaler FIR coefficients, GDC curves, or image-quality defaults.
- Line 9609 closes `imgu_css_awb_defaults`; any following defaults or file trailer are outside this chunk.

