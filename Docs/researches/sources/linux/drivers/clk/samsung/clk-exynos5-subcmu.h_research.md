# Research: sources/linux/drivers/clk/samsung/clk-exynos5-subcmu.h

## Purpose
This header defines the data contract between Exynos5 top-level clock drivers and the generic sub-CMU support code. It does not register clocks itself; it provides the structures needed to describe per-power-domain divider/gate subsets and the public init function that hands those descriptions to the runtime sub-CMU framework.

## Important APIs/data structures
- `struct exynos5_subcmu_reg_dump` describes one suspend-managed register:
  - `offset`: MMIO offset inside the parent CMU block.
  - `value`: bits to force while saving.
  - `mask`: bits under sub-CMU control.
  - `save`: scratch slot populated at runtime with saved masked bits.
- `struct exynos5_subcmu_info` is the main descriptor passed around by the framework:
  - `div_clks` / `nr_div_clks`
  - `gate_clks` / `nr_gate_clks`
  - `suspend_regs` / `nr_suspend_regs`
  - `pd_name` power-domain label used to match DT nodes.
- `void exynos5_subcmus_init(struct samsung_clk_provider *ctx, int nr_cmus, const struct exynos5_subcmu_info **cmu);` is the sole public entry point.

## Control flow
The header itself has no executable flow, but it shapes the runtime sequence. A parent clock file statically fills one or more `struct exynos5_subcmu_info` objects, then passes an array of pointers to `exynos5_subcmus_init()`. The implementation in `clk-exynos5-subcmu.c` uses the descriptor fields to defer gate IDs, create power-domain-bound child devices, register divider/gate tables later, and save/restore the listed registers during PM transitions.

## Dependencies
- The types reference Samsung clock core structures such as `struct samsung_div_clock`, `struct samsung_gate_clock`, and `struct samsung_clk_provider`, so inclusion expects the Samsung clock helper declarations to be available first or nearby in translation units.
- Uses `u32` in `struct exynos5_subcmu_reg_dump`, so standard kernel integer type headers must be visible through prior includes.

## Integration points
- Included directly by SoC-specific clock drivers such as `clk-exynos5250.c` and `clk-exynos5420.c`.
- Included by the generic implementation file `clk-exynos5-subcmu.c`.
- Encodes the naming bridge between DT power-domain labels (`pd_name`) and per-domain clock registration.

## Risks
- The descriptor is intentionally minimal, so correctness depends entirely on the caller populating all counts, masks, and clock arrays accurately.
- `pd_name` is a plain string pointer with no compile-time coupling to DT source, making label drift easy.
- `save` is mutable state inside the descriptor-owned register array; careless sharing or const assumptions would be wrong.

## Test/build signals
- Header-only validation comes from successful compilation of users and from structure-field compatibility with the sub-CMU implementation.
- The presence of one public function declaration and two small structs suggests a stable, narrowly scoped ABI within the Samsung clock driver family.
- No standalone tests or build hooks exist in the header itself.
