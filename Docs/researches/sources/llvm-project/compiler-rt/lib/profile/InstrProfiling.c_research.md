# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfiling.c

## Purpose
This file provides core raw instrumentation profiling utilities: magic/version access, dump-state marking, timestamp probing, padding calculation, and counter reset.

## Important APIs/Data Structures
Important APIs include `INSTR_PROF_PROFILE_SET_TIMESTAMP`, `__llvm_profile_get_magic`, `__llvm_profile_set_dumped`, `__llvm_profile_get_num_padding_bytes`, `__llvm_profile_get_version`, and `__llvm_profile_reset_counters`. The file uses `__llvm_profile_data`, `ValueProfNode`, and `INSTR_PROF_RAW_VERSION_VAR`.

## Control Flow
Timestamp probes are initialized from a global monotonically increasing counter when unset or set to all ones. `__llvm_profile_get_magic` chooses 32-bit or 64-bit raw-profile magic by pointer width. `__llvm_profile_reset_counters` resets temporal timestamp state, counter bytes, bitmap bytes, and value-profile node counts, then clears the dumped flag.

## Dependencies
The file depends on `InstrProfiling.h`, `InstrProfilingInternal.h`, `<limits.h>`, `<string.h>`, and the generated `InstrProfData.inc` definitions. It calls platform-provided section-boundary functions and `lprofSetProfileDumped`.

## Integration Points
The reset and metadata APIs are used by runtime dump/write paths and public instrumentation interfaces. Counter reset must match profile variants such as byte coverage and temporal profiling.

## Risks
Reset semantics differ by profile variant: byte coverage counters reset to `0xFF`, normal counters to zero, and temporal profiles reset timestamp state. Value-profile reset walks runtime node chains and assumes their layout is valid.

## Test/Build Signals
Build success indicates generated profile data definitions are available. Runtime signals include correct raw-profile magic/version and successful counter reset before subsequent dumps.
