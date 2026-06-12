# Research: sources/llvm-project/libcxx/test/extensions/libcxx/depr/depr.c.headers/include_as_c.sh.cpp

## Purpose
Checks that libc++ C wrapper headers can be parsed when the test source is deliberately compiled as C99 with libc++ on the include path. This report is scoped only to this listed source file, which is a shell-driven lit test.

## Important APIs/Data Structures
Direct includes or include templates: `<__config>`, `<complex.h>`, `<ctype.h>`, `<errno.h>`, `<fenv.h>`, `<float.h>`, `<inttypes.h>`, `<limits.h>`, `<locale.h>`, `<math.h>`, `<setjmp.h>`, `<stdalign.h>`, `<stdatomic.h>`, `<stdbool.h>`, plus 8 more. Local functions and entry points: `main`.

## Control Flow
The RUN lines compile the same source under multiple macro or compiler-flag configurations, link the produced objects when needed, and execute or verify the result according to the shell directives.

## Dependencies
Lit directives: `ADDITIONAL_COMPILE_FLAGS: -fno-modules`, `UNSUPPORTED: gcc`, `RUN: %{cxx} -c -xc %s -fsyntax-only %{flags} %{compile_flags} -std=c99`. Header dependencies are visible from includes: `<__config>`, `<complex.h>`, `<ctype.h>`, `<errno.h>`, `<fenv.h>`, `<float.h>`, `<inttypes.h>`, `<limits.h>`, `<locale.h>`, `<math.h>`, `<setjmp.h>`, `<stdalign.h>`, `<stdatomic.h>`, `<stdbool.h>`, plus 8 more.

## Integration Points
Integrates with deprecated C header wrapper coverage, platform C headers, and feature-test macro compatibility. It contributes coverage from `sources/llvm-project/libcxx/test/extensions/libcxx/depr/depr.c.headers` without requiring analysis of neighboring files beyond the named includes and lit metadata visible in this source.

## Risks
Feature gating is part of the contract; running in the wrong configuration can look like a regression or can hide real coverage.

## Test/Build Signals
Passing means every RUN command completes, including any compile, link, execution, or verify steps. The listed REQUIRES, UNSUPPORTED, XFAIL, RUN, FILE_DEPENDENCIES, and ADDITIONAL_COMPILE_FLAGS lines define the expected build signal.
