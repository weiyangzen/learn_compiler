# Research: sources/linux/drivers/pinctrl/intel/Kconfig.tng

## Purpose
This Kconfig fragment defines Intel Tangier-compatible pinctrl support, specifically the shared Tangier library and Merrifield/Moorefield platform drivers. It is sourced from the main Intel pinctrl Kconfig file.

## Important APIs/Data Structures
`PINCTRL_TANGIER` is a tristate library symbol that selects `PINMUX`, `PINCONF`, and `GENERIC_PINCONF`. `PINCTRL_MERRIFIELD` and `PINCTRL_MOOREFIELD` are user-visible tristate platform selections that select `PINCTRL_TANGIER`.

## Control Flow
The whole fragment is active only under `if X86_INTEL_MID || COMPILE_TEST`. Enabling Merrifield or Moorefield selects the Tangier library, which then drives compilation of `pinctrl-tangier.o` and the specific platform object through the Makefile.

## Dependencies
The fragment depends on Intel MID X86 support or compile testing. It relies on core pinmux and generic pinconf infrastructure but does not select gpiolib symbols itself in this fragment.

## Integration Points
The symbols map to `pinctrl-tangier.o`, `pinctrl-merrifield.o`, and `pinctrl-moorefield.o` in the Intel pinctrl Makefile. The main `Kconfig` file includes this fragment at the end of the Intel pinctrl menu.

## Risks
Because the Tangier path is separated from `PINCTRL_INTEL`, dependencies and helper APIs differ from the newer Intel PCH drivers. A platform driver that assumes the newer `PINCTRL_INTEL` library would not get it from this fragment. The `if` guard also means symbols disappear outside Intel MID or compile-test contexts.

## Test/Build Signals
Build signals are symbol visibility under `X86_INTEL_MID` or `COMPILE_TEST`, successful builds of Tangier/Merrifield/Moorefield objects, and no missing pinmux/pinconf dependency errors.
