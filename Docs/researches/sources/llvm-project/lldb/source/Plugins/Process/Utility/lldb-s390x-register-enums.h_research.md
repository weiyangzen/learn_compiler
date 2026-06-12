# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-s390x-register-enums.h

## Purpose
This header defines LLDB internal register numbers for s390x. It provides group boundaries and counts for GPR, FPR, and Linux-only registers.

## Important APIs/data structures
Inside `lldb_private`, the enum defines `lldb_r0_s390x` through `lldb_r15_s390x`, access registers `acr0`-`acr15`, PSW mask/address registers, FPRs `f0`-`f15`, `fpc`, Linux-only `orig_r2`, `last_break`, and `system_call`, plus count constants including `k_num_user_registers_s390x`.

## Control flow
The file is a pure enum declaration. First/last markers are used to derive counts by arithmetic.

## Dependencies
There are no external includes beyond the guard. `RegisterInfos_s390x.h` consumes these names when assigning LLDB register numbers.

## Integration points
s390x register contexts use the enum to construct register sets, distinguish user registers from Linux-specific additions, and map table entries to LLDB register numbers.

## Risks
Changing enum order breaks the companion `RegisterInfo` table and any code assuming user registers precede Linux-only registers. The Linux-only group is included in `k_num_registers_s390x` but excluded from `k_num_user_registers_s390x`, so consumers must choose the correct count.

## Test/build signals
The companion table's `static_assert` checks total count. Tests should verify group counts, PSW PC/flags mapping, Linux-only register visibility, and user-register set sizing.
