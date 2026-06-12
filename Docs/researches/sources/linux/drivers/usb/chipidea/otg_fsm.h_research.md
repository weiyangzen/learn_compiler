# Research: sources/linux/drivers/usb/chipidea/otg_fsm.h

## Purpose
`otg_fsm.h` defines ChipIdea OTG FSM timing constants and conditional prototypes/stubs for FSM integration.

## Important APIs/Data Structures
The header defines A-device timing constants such as `TA_WAIT_VRISE`, `TA_WAIT_VFALL`, `TA_WAIT_BCON`, `TA_AIDL_BDIS`, and `TA_BIDL_ADIS`, and B-device constants such as `TB_DATA_PLS`, `TB_SRP_FAIL`, `TB_ASE0_BRST`, `TB_SE0_SRP`, `TB_SSEND_SRP`, and `TB_AIDL_BDIS`. When `CONFIG_USB_OTG_FSM` is enabled it declares `ci_hdrc_otg_fsm_init`, `ci_otg_fsm_work`, `ci_otg_fsm_irq`, `ci_hdrc_otg_fsm_start`, and `ci_hdrc_otg_fsm_remove`; otherwise it supplies stubs.

## Control Flow
Compile-time configuration selects real FSM hooks or no-op/error stubs. The constants drive the hrtimer table in `otg_fsm.c`.

## Dependencies
It includes `<linux/usb/otg-fsm.h>` for timer enum values and FSM types. The prototypes assume `struct ci_hdrc` is visible to including files.

## Integration Points
`core.c` and `otg.c` can call FSM hooks regardless of configuration. `ci_otg_is_fsm_mode` in `ci.h` also uses `CONFIG_USB_OTG_FSM` to decide whether the real FSM path can be active.

## Risks
The timer constants must remain in the same semantic order expected by `enum otg_fsm_timer` and the arrays in `otg_fsm.c`. Disabled stubs make FSM work return `-ENXIO` and IRQ return `IRQ_NONE`, so callers must tolerate non-FSM OTG behavior.

## Test/Build Signals
Build both with and without `CONFIG_USB_OTG_FSM`. Runtime with FSM enabled should show sysfs input attributes and OTG state transitions; runtime with FSM disabled should still support simpler ID/VBUS role switching.
