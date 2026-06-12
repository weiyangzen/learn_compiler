# Research: sources/linux/include/dt-bindings/clock/samsung,exynos990.h

## Purpose
`sources/linux/include/dt-bindings/clock/samsung,exynos990.h` is the Devicetree clock binding header for Samsung Exynos990 CMU binding. Its job is to publish stable symbolic IDs for the multi-CMU Exynos990 clock namespace, so board descriptions and clock-provider code can agree on integer clock specifiers without embedding raw numbers.

## Important APIs/data structures
The public API is the set of `#define` constants in the header. The header declares 418 preprocessor constants; 417 carry literal numeric IDs with range `1..203`. Representative exported symbols include `CLK_FOUT_SHARED0_PLL`, `CLK_FOUT_SHARED1_PLL`, `CLK_FOUT_SHARED2_PLL`, `CLK_FOUT_SHARED3_PLL`, `CLK_GOUT_HSI0_DP_LINK_PCLK`, `CLK_GOUT_HSI0_D_TZPC_HSI0_PCLK`, `CLK_GOUT_HSI0_LHM_AXI_P_HSI0_CLK`, `CLK_GOUT_PERIS_TMU_TOP_PCLK`, `CLK_GOUT_PERIS_OTP_CON_BIRA_OSCCLK`, `CLK_GOUT_PERIS_OTP_CON_TOP_OSCCLK`. Header guard `_DT_BINDINGS_CLOCK_EXYNOS_990_H` protects the exported namespace. The file is organized by sections such as `CMU_TOP`, `CMU_HSI0`, `CMU_PERIC0`, `CMU_PERIC1`, `CMU_PERIS`. Dominant macro families are `CLK`, ``, which map to clock-type or block-name prefixes rather than C objects.

## Control flow
There is no executable control flow in the header. At build time the C preprocessor substitutes symbolic names into Devicetree-enabled C code or DTS preprocessing; at runtime the clock provider receives the numeric ID and resolves it through its clock registration table.

## Dependencies
It has no `#include` dependencies. The only language dependency is the C preprocessor, and the file defines no structs, functions, or inline helpers. The prefixes `FOUT`, `MOUT`, `DOUT`, and `GOUT` encode PLL outputs, muxes, dividers, and gates used by Samsung CMU-style providers.

## Integration points
The integration contract is the `clocks = <&provider ID>` style Devicetree specifier, plus any in-kernel provider arrays that use the same IDs when registering clocks. The relevant provider role is Exynos990 CMU providers. Count or sentinel macros, when present, bound provider tables and are useful for allocation and validation.

## Risks
The ABI risk is numeric instability: existing DTS blobs and in-kernel users depend on these literal values. Gaps and grouped ranges are part of the provider contract, so cleanups that compact or sort IDs can break boot-time clock lookup without producing a compile error. Another risk is name-level ambiguity: many symbols differ only by bus prefix, instance number, or source/frac/mux suffix, so reviewers need to check the exact macro rather than the peripheral family alone.

## Test/build signals
This header is validated mostly by compilation of DTS/DTSI files and clock-provider C code that include it. Useful signals are preprocessor success, dt-binding checks that accept the clock specifier cell values, and boot/runtime logs showing consumers can acquire their named clocks without `-ENOENT` or invalid-index failures. For research purposes, the file is self-contained and can be syntax-checked by confirming all exported IDs remain unique within the intended namespace or intentionally banked where documented.
