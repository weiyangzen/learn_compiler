# Research: sources/linux/arch/x86/include/asm/tdx_global_metadata.h

## Purpose
Provides a thin wrapper/ABI header for Intel TDX guest/module interface. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `tdx_sys_info_version`, `tdx_sys_info_features`, `tdx_sys_info_tdmr`, `tdx_sys_info_td_ctrl`, `tdx_sys_info_td_conf`, `tdx_sys_info`
- Notable macros/constants: `_X86_VIRT_TDX_AUTO_GENERATED_TDX_GLOBAL_METADATA_H`

## Control Flow
Macro definitions such as `_X86_VIRT_TDX_AUTO_GENERATED_TDX_GLOBAL_METADATA_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/types.h`
- Data/type definitions referenced directly: `tdx_sys_info_version`, `tdx_sys_info_features`, `tdx_sys_info_tdmr`, `tdx_sys_info_td_ctrl`, `tdx_sys_info_td_conf`, `tdx_sys_info`

## Integration Points
- Its type layouts are consumed across subsystem boundaries; notable structures include `tdx_sys_info_version`, `tdx_sys_info_features`, `tdx_sys_info_tdmr`, `tdx_sys_info_td_ctrl`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- The file participates in an ABI/shared contract, so compatibility matters more than local cleanliness.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere tdx_global_metadata.h is included.
