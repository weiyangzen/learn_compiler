# Research: sources/llvm-project/compiler-rt/test/profile/ContinuousSyncMode/basic.c

## Purpose
This file is a Continuous profile sync regression for ContinuousSyncMode. It validates continuous or online profile counter synchronization, filename handling, process interaction, or runtime relocation behavior. Source comments note: COM: The "report" and "show" commands of llvm-cov are not supported on AIX.

## Important APIs/data structures
defines or references key symbols `__llvm_profile_is_continuous_mode_enabled`, `main`.
High-signal call sites or macros include `__llvm_profile_is_continuous_mode_enabled`, `main`.

## Control flow
Runtime control starts in `main`, emits profile data later merged by llvm-profdata, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang`, `llvm-profdata`, `llvm-cov`, `FileCheck`, `not`, `%run`, `__llvm_profile`.

## Integration points
Integrates with clang profile instrumentation, compiler-rt profile runtime entry points, raw profile files, and llvm-profdata/llvm-cov verification commands.

## Risks
platform or feature gating must stay synchronized with actual runtime support; diagnostic or output wording changes can make checks brittle; profile filenames, mapping modes, and counter layouts are sensitive to runtime ABI changes.

## Test/build signals
8 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang_profgen=%t.profraw -fprofile-continuous -fcoverage-mapping -o %t.exe %s` Additional RUN lines cover 7 further compile/link/run step(s). Required features: `continuous-mode`. Uses FileCheck prefixes `CHECK-COUNTS`, `CHECK-COUNTS-NEXT`. Representative expectations mention `Counters:`; `main:`; `Hash: 0x{{.*}}`.
