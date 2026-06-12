# Research: sources/linux/tools/testing/selftests/powerpc/primitives/Makefile

## Purpose
Builds the primitives selftest program load_unaligned_zeropad against the copied PowerPC primitive headers and shared selftest rules.

## Important APIs/Data Structures
- Make variables define generated tests, local headers, flags, or libraries: `TEST_GEN_PROGS` -> `load_unaligned_zeropad`; `CFLAGS` -> `-I$(CURDIR)`.

## Control Flow
Build control flows through variable assignment, inclusion of shared selftest make fragments, object prerequisites, and per-target flag/library rules rather than runtime execution.

## Dependencies
- Depends on the surrounding kselftest make infrastructure referenced by included make fragments and target prerequisites.

## Integration Points
- The file belongs to the primitives selftest area and supports or builds low-level memory/string primitive tests isolated from the full kernel tree.
- Integration is expressed through included make fragments, object prerequisites, and per-target CFLAGS/LDLIBS.

## Risks
- Build-list drift is the main risk: missing object prerequisites or flags can make tests compile differently from their runtime assumptions.

## Test/Build Signals
- Build signal comes from Makefile variables such as `TEST_GEN_PROGS`, per-target prerequisites, and included selftest make fragments.
