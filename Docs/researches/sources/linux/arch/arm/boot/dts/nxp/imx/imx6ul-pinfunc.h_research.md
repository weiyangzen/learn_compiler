# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx6ul-pinfunc.h

## Purpose
This header defines the baseline i.MX6UL pin-function map used by Linux device trees. It converts each physical pad and alternate signal option into a symbolic macro that expands to the hardware tuple needed by i.MX pinctrl bindings. In this subset, it is also the base layer that `imx6ull-pinfunc.h` extends and partially overrides.

## Important APIs/Data Structures
The file’s key API is its macro namespace: `MX6UL_PAD_<pad>__<function>`. Each macro expands to the documented tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.

Important characteristics visible in the table:
- Pads frequently expose several mutually exclusive peripheral roles such as GPIO, UART, I2C, USDHC, ENET, CSI, ECSPI, SAI, and watchdog signals.
- Some pads provide paired DCE/DTE UART definitions under the same mux mode but different `input_val` handling.
- Input-select-sensitive signals use nonzero `input_reg` values, which implies coordination with daisy-chain registers beyond plain mux selection.
- The file includes SNVS-related pads and boot-mode/JTAG pads directly, unlike the i.MX6ULL split that moves SNVS definitions into a separate header.

As a data structure, this is a dense hardware capability table keyed by pad name, with each row encoded as a C macro instead of a struct literal.

## Control Flow
There is no executable logic. The operational path is:
1. A device-tree source includes this header.
2. A board pinctrl node selects one or more `MX6UL_PAD_*` symbols.
3. Preprocessing expands the symbols into five-cell numeric tuples.
4. The DT compiler serializes those tuples for kernel consumption.

Inside the file, the arrangement is mostly sequential by pad block:
- boot/SNVS/JTAG-related pads first
- general GPIO and peripheral-capable pads after that
- later sections for display, storage, camera, and other interfaces

The lack of `#include`, `#undef`, or alias blocks means this file acts as the canonical root table rather than a delta or compatibility shim.

## Dependencies
The header is self-contained. It depends only on:
- the C preprocessor used during DTS compilation
- downstream DTS conventions that consume five-cell pin tuples
- the corresponding Linux i.MX pinctrl implementation that interprets tuple positions consistently

In this work item, it also serves as an explicit dependency of `imx6ull-pinfunc.h`, which includes and overrides selected definitions from this file.

## Integration Points
Integration occurs wherever i.MX6UL-based DTS files declare pin groups. The macros are intended to populate SoC-specific pin lists for:
- peripheral enablement in board DTS files
- shared SoC DTSI pin group definitions
- variant layering, where a derived SoC header reuses most of this table and replaces only differing entries

Because this file already contains SNVS and boot-related pad definitions, it spans both normal and low-power/security-adjacent pad domains in a single namespace.

## Risks
- The file is declarative and broad, so errors are easy to introduce but hard to detect statically.
- Variant drift is a concrete risk: downstream SoCs like i.MX6ULL can differ in mux or daisy values, which is why that variant overrides some of these macros instead of trusting the base table unchanged.
- Mixing DCE/DTE UART macros can lead to board-level wiring mistakes if reviewers assume signal names imply direction without checking the exact macro.
- Since the table covers many subsystems, an incorrect tuple can manifest as failures in unrelated runtime drivers, obscuring root cause.

## Test/Build Signals
This file has no local tests and no executable code. The relevant signals are:
- DTS preprocessing succeeds only if macro names exist and expand cleanly.
- Device-tree compilation catches gross syntax issues but not semantic mux mistakes.
- Reuse by `imx6ull-pinfunc.h` is an implicit quality signal: the base table is broad enough to act as the shared definition layer for a close SoC variant.

At 959 lines, the file is substantial but still smaller than the i.MX6SX table, which suggests a wide yet bounded hardware mux surface for the i.MX6UL family.
