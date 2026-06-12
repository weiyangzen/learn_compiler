# Research: sources/linux/tools/arch/alpha/include/uapi/asm/errno.h

## Purpose
This header mirrors Alpha-specific errno numbering for tools that consume kernel UAPI definitions.

## Important APIs/Data Structures
It includes `asm-generic/errno-base.h` and defines Alpha-specific numeric errno values and aliases, including socket/network errors, System V style errors, filesystem/media/key errors, `EDEADLOCK`, `EFSCORRUPTED`, and `EHWPOISON`.

## Control Flow
There is no execution path; errno constants are resolved at preprocessing/compile time.

## Dependencies
It depends on generic base errno values and the Alpha ABI's historic errno assignments.

## Integration Points
Userspace tools and generated UAPI consumers include this to interpret or compile against Alpha kernel ABI error numbers.

## Risks
Errno numbers are ABI; edits can break binary/source compatibility for Alpha-specific tools. Alias definitions must remain consistent with canonical names.

## Test/Build Signals
Compile tests should verify inclusion succeeds and constants match expected Alpha UAPI values. Runtime validation is correct decoding of Alpha errno values by tools.
