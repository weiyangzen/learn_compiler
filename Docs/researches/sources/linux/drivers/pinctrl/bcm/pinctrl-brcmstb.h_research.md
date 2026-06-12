# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-brcmstb.h

## Purpose
This header defines the data contract and packing macros for Broadcom STB-style pinctrl drivers. It lets SoC-specific files describe mux bits, pad bits, pin descriptors, function tables, and probe data consumed by the shared brcmstb core.

## Important APIs/Data Structures
`MUX_BIT()`, `PAD_BIT()`, `GPIO_REGS()`, `EMMC_REGS()`, `AON_GPIO_REGS()`, and `AON_SGPIO_REGS()` encode per-pin register locations compactly into `struct pin_regs`. `GPIO_PIN()`, `AON_GPIO_PIN()`, and `AON_SGPIO_PIN()` create named pin descriptors. `struct brcmstb_pin_funcs` describes valid function selector values per pin, and `struct brcmstb_pdata` packages the SoC descriptor, GPIO range, register table, function table, function count, GPIO function ID, and function names.

## Control Flow
The header has no runtime control flow, but its macros determine how the shared core decodes register offsets and shifts. SoC files create static `brcmstb_pdata` instances and associate them with OF match data; `brcmstb_pinctrl_probe()` consumes that data at probe time.

## Dependencies
It includes Linux type and platform-device declarations and relies on pinctrl descriptor/range types being included by users. It is tightly coupled to `pinctrl-brcmstb.c`, whose `BIT_TO_REG()` and `BIT_TO_SHIFT()` logic decodes the packed values generated here.

## Integration Points
The header is included by the shared brcmstb core and BCM2712 data file. It is the stable interface that allows future Broadcom STB pinctrl variants to reuse the same core by adding only tables and compatible-specific pdata.

## Risks
The packed bit encoding is compact but non-obvious: register and shift values must fit the assumed layout and include `MUX_BIT_VALID` where required. `PAD_BIT_INVALID` is a sentinel consumed by pinconf code, so data files must use it for pins without pull registers. A mismatch between `func_count`, `func_names`, and per-pin function IDs can cause invalid debug names or rejected mux selections.

## Test/Build Signals
Build success of `pinctrl-brcmstb.c` and BCM2712 data is the direct signal. Runtime validation is indirect: mux and pull register accesses must decode to expected offsets, GPIO/AON pin names must appear correctly in pinctrl, and pins with invalid pad bits must reject pull changes.
