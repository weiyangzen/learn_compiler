# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/headers/c++2011/linkage.cc

## Purpose
This test checks C/C++ linkage hygiene by including C library headers inside `extern "C"` and ensuring libstdc++ headers do not break linkage assumptions. The concrete regression target is ensuring C library headers remain safe when pulled under `extern "C"`, including the tricky `<complex.h>` case.

## Important APIs/Data Structures
The file mostly exercises preprocessor and declaration surfaces rather than runtime code. Included headers: <bits/c++config.h>. Local callable surface: The file is mostly declarative and does not define notable local functions.

## Control Flow
Control flow is minimal: the compiler preprocesses and parses the includes under the specified dialect/options, and any failure is reported as a compile-time or preprocess-time error. Where the file re-includes another source, the second include is part of the actual test condition.

## Dependencies
Primary dependencies are the targeted standard headers and the DejaGnu driver directives: // { dg-do compile { target c++11 } }.

## Integration Points
The file integrates with the libstdc++ testsuite as a header-sanity probe. It guards against regressions in feature-test macros, include guards, warning cleanliness, namespace declarations, and compatibility with unusual compiler modes.

## Risks
These tests are intentionally narrow. They can miss semantic runtime issues, but they are effective at catching header pollution, dialect regressions, macro collisions, and accidental reliance on unsupported language/runtime features.

## Test/Build Signals
Test/build signal is entirely directive-driven: // { dg-do compile { target c++11 } }
