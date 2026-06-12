# Research: sources/linux/drivers/input/misc/mc13783-pwrbutton.c

## Purpose
`mc13783-pwrbutton.c` is a platform input driver for up to three MC13783 ON/OFF buttons. It configures debounce/reset behavior and reports each enabled button using board-supplied key codes.

## Important APIs/Data Structures
`struct mc13783_pwrb` stores the input device, parent `mc13xxx` handle, polarity-invert flags, and a three-entry keymap. Platform data `mc13xxx_buttons_platform_data` controls which buttons are enabled, key codes, debounce flags, polarity inversion, and reset enablement. Register constants target interrupt sense and power-control registers.

## Control Flow
Probe requires platform data, allocates input and private state, builds the power-control register value from button flags, locks the parent PMIC, requests IRQs for each enabled button, writes debounce/reset configuration, unlocks, sets key capabilities, registers input, and stores state. The IRQ handler reads interrupt sense state, selects the matching button by IRQ number, applies optional polarity inversion, reports the configured key, and syncs. Remove frees requested MC13xxx IRQs under the parent lock, unregisters input, and frees state.

## Dependencies
The driver depends on the MC13xxx/MC13783 MFD API, platform data, input, platform devices, and MC13xxx IRQ helpers.

## Integration Points
Board files integrate through platform data rather than OF properties. The driver reports input keys according to the supplied keymap and uses MC13xxx register/IRQ APIs for hardware access.

## Risks
Missing platform data fails probe. The IRQ handler ignores errors from `mc13xxx_reg_read()`, so failed reads can produce invalid state. IRQ request failure paths must match the subset of buttons enabled. The register mask `0x3FE` and bit positions encode several button behaviors, making platform flag interpretation important.

## Test/Build Signals
Build should include MC13xxx MFD and input support. Runtime checks should cover one, two, and three enabled buttons, polarity inversion, debounce and reset flags, registration of non-reserved key codes, IRQ cleanup on probe failures, and correct release/press state from interrupt sense bits.
