# Research: sources/linux/drivers/misc/genwqe/card_debugfs.c

## Purpose
Creates debugfs files for GenWQE cards so developers can inspect queue state, hardware registers, FFDC data, timing registers, error-injection knobs, and recovery-related settings.

## Important APIs/Data Structures
Public functions are `genwqe_init_debugfs()` and `genqwe_exit_debugfs()`. Show handlers include current/previous UID FFDC dumps, current/previous FIR register dumps, `ddcb_info`, `info`, job timers, and queue working time. It uses `struct genwqe_dev`, `struct genwqe_reg`, `struct ddcb_queue`, and `struct ddcb`.

## Control Flow
Initialization creates a per-card directory named `genwqe%d_card`. All cards get `ddcb_info`, `info`, `err_inject`, `ddcb_software_timeout`, and `kill_timeout`. Privileged PFs also get current and saved FFDC files, VF job timeout controls, queue timing files, and recovery controls. Show handlers allocate temporary register buffers, stop traps around live FFDC reads, format values with `seq_file`, then restart traps.

## Dependencies
Depends on Linux debugfs and seq_file APIs, GenWQE FFDC helpers from `card_utils.c`, queue fields from `card_ddcb.c`, and register definitions from `card_base.h`.

## Integration Points
Called from `genwqe_device_create()` after the character device is created and removed from `genwqe_device_remove()`. The files expose internal state used by queue timeout analysis, health recovery, and VF tuning.

## Risks
Debugfs knobs such as `err_inject`, timeouts, and recovery flags are writable and can perturb normal operation. Live FFDC reads stop diagnostic traps temporarily. `curr_regs_show()` allocates a buffer and does not free it before returning, which is a memory leak in this source. The removal function name is misspelled `genqwe_exit_debugfs`, so callers must use that spelling.

## Test/Build Signals
Build depends on `CONFIG_DEBUG_FS` support being available through kernel headers. Runtime signals are the presence of per-card debugfs entries, readable queue/register dumps, writable debug variables, and absence of faults while reading live FFDC under load.
