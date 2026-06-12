# Research: sources/llvm-project/lld/MachO/Arch/ARM64.cpp

## Purpose
Implements the Mach-O `TargetInfo` specialization for 64-bit ARM64. It supplies ARM64 relocation metadata, lazy-bind stubs, stub-helper code, Objective-C message-send stubs, range-extension thunks, and ICF safe-thunk support.

## Important APIs and Data Structures
The private `ARM64` class derives from `ARM64Common` and overrides stub emission, Objective-C stub emission, thunk population, and ICF thunk helpers. `relocAttrsArray` defines accepted relocation forms and attributes for ARM64 Mach-O relocations. Static instruction arrays such as `stubCode`, `stubHelperHeaderCode`, `objcStubsFastCode`, `objcStubsSmallCode`, `thunkCode`, and `icfSafeThunkCode` are architecture templates patched by helper routines from `ARM64Common.h`.

## Control Flow
`createARM64TargetInfo()` returns a singleton `ARM64`. The constructor initializes CPU type, relocation kinds, unwind mode, branch ranges, stub sizes, Objective-C stub sizes, and relocation attribute tables. Stub writers delegate to shared ARM64 helpers. `writeObjCMsgSendStub()` chooses fast GOT-based code or small direct-branch code according to `config->objcStubsMode`. `populateThunk()` creates an adrp/add/br thunk section with PAGEOFF12 and PAGE21 relocations. ICF safe thunks use a single BRANCH26 relocation to the retained target.

## Dependencies
This file depends on `ARM64Common.h`, input-section and symbol models, synthetic sections such as GOT/stubs, `Target.h`, Mach-O constants, compact unwind encodings, and linker globals `config`, `target`, and `in`.

## Integration Points
The writer calls these hooks when producing `__stubs`, `__stub_helper`, `__objc_stubs`, branch-extension thunks, and safe ICF thunks. `ConcatOutputSection.cpp` relies on `populateThunk()`, while `ICF.cpp` relies on `initICFSafeThunkBody()`, `getThunkBranchTarget()`, and `getICFSafeThunkSize()`.

## Risks
Instruction encodings must match relocation helper assumptions. Small Objective-C stubs are only valid when `_objc_msgSend` can be reached directly or through the normal stubs section. Branch ranges, stub sizes, and thunk sizes affect layout; wrong values can cause late relocation overflow or malformed lazy binding. ICF thunk target extraction assumes exactly one relocation.

## Test and Build Signals
This file is built through `lldMachO` in `CMakeLists.txt`. Useful signals are Mach-O ARM64 tests for stubs, lazy binding, Objective-C stubs, branch-range thunks, branch addends, compact unwind mode, and `--icf=safe_thunks`.
