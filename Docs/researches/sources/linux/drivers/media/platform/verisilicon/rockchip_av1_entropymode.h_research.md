# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_av1_entropymode.h

## Purpose
This header defines Rockchip AV1 entropy-mode constants, enums, CDF storage structures, and exported CDF management APIs. It is the layout contract for AV1 entropy probabilities shared between default-table initialization, reference-context storage, and the hardware decode path.

## Important APIs/Data Structures
- Dimension macros such as `AV1_INTRA_MODES`, `NUM_REF_FRAMES`, `TX_SIZES`, `TOKEN_CDF_Q_CTXS`, `SIG_COEF_CONTEXTS`, and `CDF_SIZE(x)`.
- `ICDF(x)`: converts a probability value into the inverse-CDF representation used by the tables.
- Enums for AV1 block sizes, filter-intra modes, frame type, transform size, motion mode, prediction mode, and partition type.
- `struct mvcdfs`: grouped motion-vector CDFs for joint/sign/class/fraction/high-precision/bit probabilities.
- `struct av1cdfs`: full hardware/software CDF state for partitions, modes, references, motion, palettes, CFL, transform types, coefficient CDFs, EOB flags, and padding.
- Exported functions: `rockchip_av1_store_cdfs()`, `rockchip_av1_get_cdfs()`, `rockchip_av1_set_default_cdfs()`, and `rockchip_av1_default_coeff_probs()`.

## Control Flow
There is no executable control flow in the header. It constrains the memory layout and legal dimensions used by `rockchip_av1_entropymode.c` and any AV1 decode code that stores active/reference CDFs.

## Dependencies
- Includes `<linux/types.h>` for `u16` and `u32`.
- Forward-declares `struct hantro_ctx` so CDF reference-management functions can be prototyped without including the full Hantro context definition.
- The layout is consumed by `rockchip_av1_entropymode.c` and by AV1 decoder code through `ctx->av1_dec`.

## Integration Points
- `struct av1cdfs` instances are stored per reference frame in the AV1 hardware context and selected by `rockchip_av1_get_cdfs()`.
- `struct mvcdfs` is used both inside `struct av1cdfs` and separately for intrabc/non-DV CDF state.
- The exported default-initialization functions let AV1 context setup seed CDF memory before frame decoding.
- Constants mirror AV1 syntax dimensions and therefore anchor table declarations in the `.c` file.

## Risks
- Any change to struct field order, padding, or array dimensions can break the hardware-facing CDF memory layout.
- The header uses many AV1 syntax constants; inconsistent updates can allow compilation while producing incorrectly sized tables.
- `dummy*` padding fields are layout-significant and should be treated as part of the ABI.
- Forward declaration keeps compile dependencies light but hides assumptions about the required `hantro_ctx->av1_dec` shape from this header.

## Test/Build Signals
- Build catches missing type definitions and most table-to-field size mismatches through `sizeof`-based copies.
- AV1 conformance coverage is needed to validate semantic layout correctness, especially coefficient, motion-vector, and palette sections.
- Static layout checks or hardware memory dumps would be useful signals if this header changes.
