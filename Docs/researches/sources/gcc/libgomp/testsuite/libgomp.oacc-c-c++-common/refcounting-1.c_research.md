# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/refcounting-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It verifies device mapping reference counts and lifetime teardown behavior. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc enter data create(s.a, s.b)`, `#pragma acc exit data delete(s.a)`, `#pragma acc exit data delete(s.b)`.
- Runtime/API symbols: `acc_is_present`.
- Defined entry points/helpers: `main`.
- Important state/macros: `struct s`; `char a;`; `char b;`; `struct s s;`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 3 OpenACC pragma site(s), 0 loop construct(s), and 4 explicit assertion/abort check(s).

## Dependencies
- System headers: `<assert.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `enter`, `exit`.
- OpenACC runtime integration: `acc_is_present`.
- Harness integration: `{ dg-skip-if "" { *-*-* } { "-DACC_MEM_SHARED=1" } }`.

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Mapping/presence tests are tightly coupled to libgomp reference-count and descriptor bookkeeping, so small runtime ownership changes can alter pass/fail behavior.

## Test/Build Signals
- `{ dg-skip-if "" { *-*-* } { "-DACC_MEM_SHARED=1" } }`
- Static signal summary: 1 function definition(s), 3 OpenACC pragma site(s), 4 explicit assertion/abort check(s).
