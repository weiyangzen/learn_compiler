# Research: sources/linux/arch/alpha/kernel/srm_env.c

## Purpose
This file exposes Alpha SRM firmware environment variables through `/proc`, allowing userspace to inspect and modify SRM settings when the machine is booted under SRM firmware.

## Important APIs/Data Structures
`srm_env_t` maps friendly variable names to SRM environment IDs. `srm_named_entries[]` seeds a set of well-known variables such as `boot_dev`, `boot_file`, and `tty_dev`. The procfs implementation uses `srm_env_proc_show()`, `srm_env_proc_open()`, and `srm_env_proc_write()`, grouped under `srm_env_proc_ops`.

The module maintains three proc directory handles: `base_dir`, `named_dir`, and `numbered_dir`.

## Control Flow
Module insertion enters `srm_env_init()`. It first verifies `alpha_using_srm`, because the callback interface is meaningful only under SRM. It then creates `/proc/srm_environment`, plus `named_variables` and `numbered_variables` subdirectories. For each known name it creates a writable proc entry tied to the corresponding SRM variable ID, and it also creates numeric entries for all IDs 0 through 255.

Reads go through `srm_env_proc_show()`, which allocates a temporary page, calls `callback_getenv()`, and writes the returned bytes into the `seq_file` if SRM reports success. Writes copy user data into a temporary page, call `callback_setenv()`, then loop on `callback_save_env()` until SRM completes the save request.

Module removal simply deletes the subtree in `srm_env_exit()`.

## Dependencies
This file depends on procfs, `seq_file`, Alpha console callback routines (`callback_getenv`, `callback_setenv`, `callback_save_env`), and the architecture-global `alpha_using_srm` flag.

## Integration Points
It integrates with SRM firmware through callback entry points and with userspace through procfs. The friendly-name table provides a higher-level interface over raw numeric firmware variable IDs.

## Risks
Firmware environment mutation is inherently sensitive. A bad write can change boot behavior or console routing. The code trusts SRM callback semantics and uses temporary page buffers, so failures are largely firmware- or callback-driven rather than isolated to procfs. It also intentionally refuses to operate when Linux was not booted in an SRM-detectable environment.

## Test/Build Signals
Build signals include `module_init(srm_env_init)` and `module_exit(srm_env_exit)` plus linkage to SRM callback symbols. Runtime signals are creation of `/proc/srm_environment/*`, successful reads of known variables, and persisted writes after `callback_save_env()`.
