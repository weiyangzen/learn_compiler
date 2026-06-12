# Research: sources/llvm-project/lldb/unittests/Target/DynamicRegisterInfoTest.cpp

## Purpose
This file tests construction of LLDB dynamic register metadata, especially supplementary registers and invalidate-register relationships.

## Important APIs/Data Structures
Important types are `DynamicRegisterInfo`, `DynamicRegisterInfo::Register`, `RegisterInfo`, `ArchSpec`, and helper function `addSupplementaryRegister`. The fixture stores source register records in `m_regs` and the finalized `DynamicRegisterInfo` in `m_dyninfo`.

## Control Flow
Helpers add test registers with names, groups, byte sizes, value registers, and invalidation registers. `addSupplementaryRegister` verifies that subregisters such as `eax`, `ax`, `ah`, and `al` update invalidation lists symmetrically with `rax`. `SetRegisterInfo` checks byte offsets and indirect invalidation expansion after finalizing the dynamic register set.

## Dependencies
Dependencies include `lldb/Target/DynamicRegisterInfo.h`, `lldb/Utility/ArchSpec.h`, gtest, and gmock matchers.

## Integration Points
Dynamic register metadata is used by process plugins, register contexts, expression evaluation, and invalidation after register writes. These tests protect register layout and alias invalidation semantics.

## Risks
Incorrect byte offsets can corrupt register reads/writes. Incomplete invalidation propagation leaves stale subregister or base-register values in caches.

## Test/Build Signals
Signals are exact expected `value_regs`, `invalidate_regs`, and byte offsets before and after `SetRegisterInfo`. Failures show dynamic-register relationship regressions.
