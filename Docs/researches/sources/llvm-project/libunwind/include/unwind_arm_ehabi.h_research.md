# Research: sources/llvm-project/libunwind/include/unwind_arm_ehabi.h

## Purpose
This header defines ARM EHABI-specific unwind types, exception object layout, personality signature, virtual register set APIs, and inline compatibility helpers.

## Important APIs/Data Structures
Important definitions include `_Unwind_State` flags, `_Unwind_EHT_Header`, `_Unwind_Control_Block`/`_Unwind_Exception`, `_Unwind_Exception_Class`, `_Unwind_Personality_Fn`, VRS enums (`_Unwind_VRS_RegClass`, `_Unwind_VRS_DataRepresentation`, `_Unwind_VRS_Result`), and functions `_Unwind_VRS_Get/Set/Pop`, `_Unwind_Complete`, and `__gnu_unwind_frame`.

## Control Flow
The header declares base raise/resume/delete APIs with SJLJ-dependent names. Inline helpers `_Unwind_GetGR`, `_Unwind_SetGR`, `_Unwind_GetIP`, and `_Unwind_SetIP` delegate to VRS operations and preserve/remove the ARM Thumb bit as needed.

## Dependencies
It relies on common types and `_Unwind_Reason_Code` from `unwind.h`, plus standard integer types included before it.

## Integration Points
`unwind.h` includes this header for ARM EHABI targets. ARM exception handling and personality routines use the control block and VRS APIs to inspect and modify unwind state.

## Risks
The control block layout and 8-byte alignment are ABI-defined and must not drift. The inline helpers intentionally must remain inline for libgcc compatibility; changing them to extern declarations would break linking/ABI expectations.

## Test/Build Signals
ARM EHABI exception tests and VRS register tests validate this file. Cross-building for ARM without DWARF EH should select this path.
