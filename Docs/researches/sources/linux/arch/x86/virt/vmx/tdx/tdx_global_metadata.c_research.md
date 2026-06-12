# Research: sources/linux/arch/x86/virt/vmx/tdx/tdx_global_metadata.c

## Purpose
Provides generated helpers that read the TDX module's global metadata schema through repeated `TDH_SYS_RD` calls. It centralizes field IDs and copies them into the kernel's `tdx_sys_info` cache.

## Important APIs/Data Structures
- `get_tdx_sys_info_*()` helpers for version, features, TDMR limits, TD control sizing, and TD configuration.
- `get_tdx_sys_info(struct tdx_sys_info *sysinfo)`: top-level orchestrator used by `tdx.c`.
- Consumes `read_sys_metadata_field()` supplied by the includer and fills nested structures such as `tdx_sys_info_version`, `tdx_sys_info_tdmr`, and `tdx_sys_info_td_conf`.

## Control Flow
Each helper performs a sequence of metadata reads keyed by hard-coded field IDs. Failure short-circuits later reads. The TD configuration reader additionally validates that `num_cpuid_config` fits local arrays before iterating leaf/value tables. The top-level helper reads version first, logs it, then fetches the remaining sections in order.

## Dependencies
- Not standalone: the file explicitly expects to be included into a translation unit that provides `read_sys_metadata_field()`, type definitions, `ARRAY_SIZE`, and logging.
- Depends on the TDX metadata field ID scheme staying stable.

## Integration Points
- `tdx.c` includes and uses these helpers during `init_tdx_module()` before TDMR construction.
- The populated `tdx_sys_info` drives feature checks, TDMR sizing, PAMT entry sizing, and TD parameter validation elsewhere.

## Risks
- Generated field IDs are opaque magic constants; if they drift from the module ABI, failures surface only at boot/runtime.
- Array bounds are checked, but only after some reads occur; malformed metadata still causes partial state population before returning `-EINVAL`.

## Test/Build Signals
- Build signal is the file comment itself: it only compiles as an include fragment, not as an independent object.
- Runtime signal is the `pr_info("Module version...")` log emitted by `get_tdx_sys_info()`.
- Validation is effectively integration-time: successful metadata reads are prerequisite for TDX enablement.
