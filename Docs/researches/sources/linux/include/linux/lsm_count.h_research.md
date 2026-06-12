# Research: sources/linux/include/linux/lsm_count.h

## Purpose
Computes the maximum number of enabled Linux Security Modules at compile time.

## Important APIs/Data Structures
Configuration macros such as `CAPABILITIES_ENABLED`, `SELINUX_ENABLED`, `SMACK_ENABLED`, `APPARMOR_ENABLED`, `BPF_LSM_ENABLED`, `IMA_ENABLED`, and `IPE_ENABLED` expand to `1,` when their LSM is enabled. `COUNT_LSMS` and `MAX_LSM_COUNT` count those arguments; without `CONFIG_SECURITY`, `MAX_LSM_COUNT` is 0.

## Control Flow
All behavior is preprocessor-driven. The macro list includes a skipped argument to account for trailing comma behavior.

## Dependencies
Includes `linux/args.h` for `COUNT_ARGS`.

## Integration Points
`lsm_hooks.h` uses `MAX_LSM_COUNT` to size per-hook static-call arrays, so this compile-time count directly affects LSM dispatch table sizing.

## Risks
Adding a new built-in LSM without updating this header can under-size static call tables. Count logic must preserve comma handling across zero and nonzero enabled sets.

## Test/Build Signals
Build different LSM combinations and verify `MAX_LSM_COUNT` is sufficient for static call table initialization. All-disabled security builds should produce zero.
