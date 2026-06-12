# Research: sources/linux/include/dt-bindings/clock/rockchip,rk3562-cru.h

## Purpose
`sources/linux/include/dt-bindings/clock/rockchip,rk3562-cru.h` is the Devicetree clock binding header for Rockchip RK3562 CRU binding. Its job is to publish stable symbolic IDs for the RK3562 main clock namespace, so board descriptions and clock-provider code can agree on integer clock specifiers without embedding raw numbers.

## Important APIs/data structures
The public API is the set of `#define` constants in the header. The header declares 364 preprocessor constants; 363 carry literal numeric IDs with range `0..365`. Representative exported symbols include `PLL_DMPLL0`, `PLL_APLL`, `PLL_GPLL`, `PLL_VPLL`, `CLK_UART3_FRAC`, `CLK_UART3`, `SCLK_UART3`, `PCLK_CRYPTO_S`, `CLK_CORE_CRYPTO_S`, `CLK_PKA_CRYPTO_S`. Header guard `_DT_BINDINGS_CLK_ROCKCHIP_RK3562_H` protects the exported namespace. The file is organized by sections such as `cru-clocks indices`, `cru plls`, `cru clocks`. Dominant macro families are `CLK`, `PCLK`, `HCLK`, `ACLK`, `SCLK`, `DCLK`, `PLL`, `MCLK`, which map to clock-type or block-name prefixes rather than C objects.

## Control flow
There is no executable control flow in the header. At build time the C preprocessor substitutes symbolic names into Devicetree-enabled C code or DTS preprocessing; at runtime the clock provider receives the numeric ID and resolves it through its clock registration table.

## Dependencies
It has no `#include` dependencies. The only language dependency is the C preprocessor, and the file defines no structs, functions, or inline helpers. The prefixes `PLL`, `ARMCLK`, `ACLK`, `HCLK`, `PCLK`, `SCLK`, `DCLK`, and related block names encode Rockchip CRU clock classes and bus domains.

## Integration points
The integration contract is the `clocks = <&provider ID>` style Devicetree specifier, plus any in-kernel provider arrays that use the same IDs when registering clocks. The relevant provider role is Rockchip CRU provider. Count or sentinel macros, when present, bound provider tables and are useful for allocation and validation.

## Risks
The ABI risk is numeric instability: existing DTS blobs and in-kernel users depend on these literal values. Gaps and grouped ranges are part of the provider contract, so cleanups that compact or sort IDs can break boot-time clock lookup without producing a compile error. Another risk is name-level ambiguity: many symbols differ only by bus prefix, instance number, or source/frac/mux suffix, so reviewers need to check the exact macro rather than the peripheral family alone.

## Test/build signals
This header is validated mostly by compilation of DTS/DTSI files and clock-provider C code that include it. Useful signals are preprocessor success, dt-binding checks that accept the clock specifier cell values, and boot/runtime logs showing consumers can acquire their named clocks without `-ENOENT` or invalid-index failures. For research purposes, the file is self-contained and can be syntax-checked by confirming all exported IDs remain unique within the intended namespace or intentionally banked where documented.
