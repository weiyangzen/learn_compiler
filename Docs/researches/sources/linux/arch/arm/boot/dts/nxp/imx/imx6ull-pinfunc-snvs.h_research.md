# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc-snvs.h

## Purpose
This header defines the SNVS-domain pin-function table for i.MX6ULL. Unlike the broader `imx6ul-pinfunc.h`, it is narrowly scoped to boot-mode and SNVS tamper pads, exposing them as DTS-friendly symbolic tuples. The split into a dedicated file indicates that the SNVS pad bank is treated as a separate pinctrl domain in the i.MX6ULL device-tree layout.

## Important APIs/Data Structures
Every exported symbol is a macro of the form `MX6ULL_PAD_<pad>__GPIO5_IOxx`, and each expands to the standard five-field tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.

File-local structure highlights:
- Only 12 pad definitions are present: `BOOT_MODE0`, `BOOT_MODE1`, and `SNVS_TAMPER0` through `SNVS_TAMPER9`.
- Every definition maps to GPIO functionality on bank 5.
- Every entry uses `input_reg = 0x0000`, `mux_mode = 0x5`, and `input_val = 0x0`, so the meaningful variation is mostly the register offsets and target GPIO index.

This makes the header less of a multiplexing matrix and more of a compact register-offset map for the SNVS bank’s GPIO exposure.

## Control Flow
There is no runtime control flow and almost no preprocessor branching:
1. A DTS file includes this header when it needs SNVS-domain pad constants.
2. A pinctrl node references one of the macros.
3. The preprocessor substitutes the numeric tuple.
4. The device-tree compiler emits the resulting cells into the DTB.

Internally the file is just:
- include guard
- tuple-format comment
- fixed list of 12 macro definitions
- include guard end

## Dependencies
The file is self-contained and does not include other headers. Its real dependency is external contract compatibility: the tuple layout must match the i.MX SNVS pinctrl binding expected by DTS consumers and the kernel pinctrl driver.

It is conceptually related to `imx6ull-pinfunc.h`, but there is no direct include relationship in this file.

## Integration Points
This header integrates with device-tree descriptions that configure:
- SNVS tamper pins as GPIOs
- boot mode pins when repurposed in board design
- SNVS-specific pinctrl groups distinct from the main IOMUXC block

The dedicated namespace prevents these low-power/security-adjacent pads from being conflated with the larger main-domain pad table.

## Risks
- The narrow scope means omissions are costly: if a needed SNVS alternate function is absent, board DTS authors have no symbol to reference from this header.
- Because every entry looks structurally similar, off-by-one register or GPIO numbering mistakes would be easy to miss in review.
- The separation from the main i.MX6ULL pinfunc table creates an integration risk if a board author includes only the main header and forgets the SNVS companion definitions.

## Test/Build Signals
This file has no local tests. Relevant validation signals are minimal but clear:
- DTS builds will fail if a referenced SNVS macro is missing.
- Syntax confidence is high because the file is small and mechanically regular.
- Functional validation still requires hardware behavior checks, especially for tamper pins that may have board-specific electrical or security expectations.

At 26 lines total, this is the smallest file in the assigned subset and is best understood as a focused companion table rather than a full mux catalog.
