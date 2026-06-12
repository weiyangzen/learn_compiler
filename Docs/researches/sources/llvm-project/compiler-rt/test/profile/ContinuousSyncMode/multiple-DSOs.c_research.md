# Research: sources/llvm-project/compiler-rt/test/profile/ContinuousSyncMode/multiple-DSOs.c

## Purpose
This file is a Continuous profile sync regression for ContinuousSyncMode. It validates continuous or online profile counter synchronization, filename handling, process interaction, or runtime relocation behavior. Source comments note: CHECK-LABEL: Counters: CHECK-NEXT:   dso1:

## Important APIs/data structures
defines or references key symbols `dso1`, `dso2`, `main`.
High-signal call sites or macros include `dso1`, `dso2`, `main`.

## Control flow
Runtime control starts in `main`, emits profile data later merged by llvm-profdata, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang`, `llvm-profdata`, `FileCheck`, `env`, `%run`, `LLVM_PROFILE_FILE`.

## Integration points
Integrates with clang profile instrumentation, compiler-rt profile runtime entry points, raw profile files, and llvm-profdata/llvm-cov verification commands.

## Risks
platform or feature gating must stay synchronized with actual runtime support; diagnostic or output wording changes can make checks brittle; profile filenames, mapping modes, and counter layouts are sensitive to runtime ABI changes; process/thread scheduling can expose timing or cleanup assumptions.

## Test/build signals
7 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `echo "void dso1(void) {}" > %t.dso1.c` Additional RUN lines cover 6 further compile/link/run step(s). Required features: `darwin`. Uses FileCheck prefixes `CHECK-LABEL`, `CHECK-NEXT`. Representative expectations mention `Counters:`; `dso1:`; `Hash: 0x{{.*}}`.
