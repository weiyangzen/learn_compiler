# Research: sources/linux/include/dt-bindings/clock/samsung,exynos2200-cmu.h

## Purpose
`sources/linux/include/dt-bindings/clock/samsung,exynos2200-cmu.h` is the Devicetree clock binding header for Samsung Exynos2200 CMU binding. Its job is to publish stable symbolic IDs for the multi-CMU Exynos2200 clock namespace, so board descriptions and clock-provider code can agree on integer clock specifiers without embedding raw numbers.

## Important APIs/data structures
The public API is the set of `#define` constants in the header. The header declares 390 preprocessor constants; 389 carry literal numeric IDs with range `1..245`. Representative exported symbols include `CLK_FOUT_SHARED0_PLL`, `CLK_FOUT_SHARED1_PLL`, `CLK_FOUT_SHARED2_PLL`, `CLK_FOUT_SHARED3_PLL`, `CLK_DOUT_CMU_DIV_G3D_SWITCH`, `CLK_DOUT_CMU_DIV_G3D_SWITCH_SM`, `CLK_DOUT_CMU_DIV_GNPU_NOC`, `CLK_DOUT_CLKVTS_NOC`, `CLK_DOUT_CLKVTS_SERIAL_LIF`, `CLK_DOUT_CLKVTS_SERIAL_LIF_CORE`. Header guard `_DT_BINDINGS_CLOCK_EXYNOS2200_H` protects the exported namespace. The file is organized by sections such as `CMU_TOP`, `CMU_ALIVE`, `CMU_PERIS`, `CMU_CMGP`, `CMU_HSI0`, `CMU_PERIC0`, `CMU_PERIC1`, `CMU_PERIC2`, and 2 more. Dominant macro families are `CLK`, ``, which map to clock-type or block-name prefixes rather than C objects.

## Control flow
There is no executable control flow in the header. At build time the C preprocessor substitutes symbolic names into Devicetree-enabled C code or DTS preprocessing; at runtime the clock provider receives the numeric ID and resolves it through its clock registration table.

## Dependencies
It has no `#include` dependencies. The only language dependency is the C preprocessor, and the file defines no structs, functions, or inline helpers. The prefixes `FOUT`, `MOUT`, `DOUT`, and `GOUT` encode PLL outputs, muxes, dividers, and gates used by Samsung CMU-style providers.

## Integration points
The integration contract is the `clocks = <&provider ID>` style Devicetree specifier, plus any in-kernel provider arrays that use the same IDs when registering clocks. The relevant provider role is Exynos2200 CMU providers. Count or sentinel macros, when present, bound provider tables and are useful for allocation and validation.

## Risks
The ABI risk is numeric instability: existing DTS blobs and in-kernel users depend on these literal values. Gaps and grouped ranges are part of the provider contract, so cleanups that compact or sort IDs can break boot-time clock lookup without producing a compile error. Another risk is name-level ambiguity: many symbols differ only by bus prefix, instance number, or source/frac/mux suffix, so reviewers need to check the exact macro rather than the peripheral family alone.

## Test/build signals
This header is validated mostly by compilation of DTS/DTSI files and clock-provider C code that include it. Useful signals are preprocessor success, dt-binding checks that accept the clock specifier cell values, and boot/runtime logs showing consumers can acquire their named clocks without `-ENOENT` or invalid-index failures. For research purposes, the file is self-contained and can be syntax-checked by confirming all exported IDs remain unique within the intended namespace or intentionally banked where documented.
