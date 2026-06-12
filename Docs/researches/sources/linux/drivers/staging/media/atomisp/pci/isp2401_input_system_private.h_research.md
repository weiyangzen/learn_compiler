# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2401_input_system_private.h

## Purpose
Provides private inline helpers to access and dump ISP2401 ibuf-controller state.

## Important APIs/Data Structures
Functions include `ibuf_ctrl_reg_load()`, `ibuf_ctrl_reg_store()`, `ibuf_ctrl_get_proc_state()`, `ibuf_ctrl_get_state()`, and `ibuf_ctrl_dump_state()`. They fill `ibuf_ctrl_proc_state_t` and `ibuf_ctrl_state_t` from register banks.

## Control Flow
Register access validates controller IDs and base addresses, then loads/stores 32-bit registers. State collection reads global status and iterates per process using `_IBUF_CNTRL_PROC_REG_ALIGN`; dump prints each collected field with `ia_css_print()`.

## Dependencies
Includes `input_system_public.h`, `device_access.h`, `assert_support.h`, and `print_support.h`. Depends heavily on ibuf register constants and arrays such as `IBUF_CTRL_BASE` and `N_IBUF_CTRL_PROCS`.

## Integration Points
Used by debug and diagnostics code for ISP2401 input buffering.

## Risks
The dump function is verbose and assumes a populated state object. Process register offsets must match hardware layout exactly.

## Test/Build Signals
Compile catches missing register/state definitions. Diagnostic tests should compare dumped ibuf state against known hardware or simulation states.
