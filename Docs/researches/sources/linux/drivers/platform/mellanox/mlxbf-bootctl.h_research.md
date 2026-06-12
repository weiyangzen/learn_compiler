# Research: sources/linux/drivers/platform/mellanox/mlxbf-bootctl.h

## Purpose
`mlxbf-bootctl.h` defines the BlueField boot-control SMCCC command numbers, reset action values, fuse-status selectors, and limits used by `mlxbf-bootctl.c`. It is the local firmware ABI contract between the boot-control driver and the BlueField trusted firmware SiP service.

## Important APIs and Data Structures
- SMC command IDs cover post-reset watchdog control, first and second reset actions, fuse status, eMMC reset, DIMM info, firmware reset, manufacturing information get/set/lock, large ICM get/set, OS-up signaling, RTC low-battery get/clear, and SiP service query calls.
- Reset action values include `MLXBF_BOOTCTL_EXTERNAL`, `MLXBF_BOOTCTL_EMMC`, `MLNX_BOOTCTL_SWAP_EMMC`, `MLXBF_BOOTCTL_EMMC_LEGACY`, and `MLXBF_BOOTCTL_NONE`.
- Fuse selectors distinguish lifecycle status from secure-boot key status.
- Large ICM constants define string parsing base/limit context and valid minimum, maximum, and granularity values.
- Service metadata constants define the expected SiP service version and number of service calls.

## Control Flow
- This header has no executable control flow. Callers pass the command macros to `arm_smccc_smc()` and interpret return registers according to each comment block.
- `mlxbf-bootctl.c` uses the reset-action constants to translate sysfs strings to firmware arguments and uses the ICM bounds to validate sysfs writes before issuing SMC calls.

## Dependencies
- The file is self-contained apart from standard integer assumptions inherited from kernel compilation.
- Its values must match the BlueField firmware ABI; there is no runtime discovery for individual command numbers.

## Integration Points
- Included by `mlxbf-bootctl.c`.
- The command values integrate Linux sysfs controls with the Arm trusted firmware SiP service.
- The reset action and fuse selector values are user-visible indirectly through the boot-control sysfs attributes.

## Risks
- Any change to command IDs or argument constants without matching firmware changes would break boot-control operations.
- Comments describe firmware semantics such as persistence across resets; driver behavior and management tooling rely on those semantics.
- `MLNX_BOOTCTL_SWAP_EMMC` uses a different prefix from nearby `MLXBF_*` names, so mechanical renaming could break existing references.

## Test and Build Signals
- Compile validation is the main signal: users include the header and should resolve all command IDs.
- Runtime confirmation comes through `mlxbf-bootctl.c` probe and sysfs operations succeeding against the expected SiP UUID/version.
- Boundary tests should use the ICM size constants to verify accepted and rejected sysfs writes.
