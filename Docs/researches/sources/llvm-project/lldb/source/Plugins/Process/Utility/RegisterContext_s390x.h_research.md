# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContext_s390x.h

## Purpose
This header defines SystemZ/s390x DWARF and EHFrame register numbers for LLDB. It records the numbering used for GPRs, floating/vector registers, access registers, program status word fields, and high vector registers.

## Important APIs/data structures
The file contains one enum. It assigns r0-r15 at 0-15, f0/f2/f4/f6/f1/... at 16-31 in ABI order, access registers acr0-acr15 at 48-63, `pswm`/`pswa` at 64-65, and vector registers v16-v31 beginning at 68 with the same ABI ordering pattern as the low floating/vector registers.

## Control flow
There is no runtime control flow. This is a constant definition header used by register metadata.

## Dependencies
The file has no external includes. It only contributes register-number symbols under an include guard.

## Integration points
s390x register-info tables and unwind code use these constants to fill `RegisterInfo` kind mappings and resolve DWARF register references.

## Risks
The non-linear floating/vector register order is a key risk; replacing it with numeric register order would break ABI compatibility. PSW mask/address numbering must also remain stable for control-flow reconstruction.

## Test/build signals
Compile failures identify missing constants. Runtime signals should include s390x unwind tests, DWARF expression tests, and register dump checks for access and vector register numbering.
