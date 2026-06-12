# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd.h

## Purpose
`s5p_mfc_cmd.h` defines the abstract command interface used by the MFC driver to send firmware commands across hardware generations.

## Important APIs/Data Structures
`MAX_H2R_ARG` defines four host-to-RISC arguments for legacy command paths. `struct s5p_mfc_cmd_args` stores those arguments. `struct s5p_mfc_hw_cmds` is the command vtable with callbacks for generic host-to-RISC command issue, system init, sleep, wakeup, open instance, and close instance. `s5p_mfc_init_hw_cmds(struct s5p_mfc_dev *dev)` installs the correct vtable into the device.

## Control Flow
The header declares the vtable; control flow is implemented by `s5p_mfc_cmd.c` and the version-specific backends. Callers in control and operation code invoke callbacks through `dev->mfc_cmds`, usually via `s5p_mfc_hw_call`.

## Dependencies
It includes `s5p_mfc_common.h` for `struct s5p_mfc_dev` and `struct s5p_mfc_ctx` declarations and shared state.

## Integration Points
It connects `s5p_mfc_ctrl.c` hardware lifecycle code with `s5p_mfc_cmd_v5.c` and `s5p_mfc_cmd_v6.c`. The operation backends can also issue lower-level commands through `cmd_host2risc`.

## Risks
Callback signatures are part of a cross-file ABI. Changing them requires synchronized updates to both command backends and all callers. v6 ignores the argument structure through an adapter, so callers must not assume `cmd_host2risc` arguments are honored on all generations.

## Test/Build Signals
Compilation validates callback signatures. Runtime signals are completion interrupts matching the command issued: SYS_INIT, SLEEP, WAKEUP, OPEN_INSTANCE, and CLOSE_INSTANCE.
