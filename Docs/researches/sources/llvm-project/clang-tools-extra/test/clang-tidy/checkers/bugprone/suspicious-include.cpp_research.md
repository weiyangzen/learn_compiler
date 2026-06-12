# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-include.cpp

## Purpose
This fixture tests `bugprone-suspicious-include`, which warns when a C/C++ source file appears to include another implementation file rather than a header. It also verifies ignored include names through an `IgnoredRegex` option.

## Important APIs/Data Structures
The file consists of preprocessor directives: `#include "a.cpp"`, `#include "i.cpp"`, `#include "b.h"`, `#include_next <c.c>`, spaced `# include <c.cc>`, `# include <c.cxx>`, and ignored `#include "moc_foo.cpp"`.

## Control Flow
There is no runtime control flow. The checker observes preprocessor include events and FileCheck validates diagnostics on suspicious include directives.

## Dependencies
The RUN line configures `bugprone-suspicious-include.IgnoredRegex: 'moc_.*'`, adds `-isystem %S/../Inputs/Headers`, and enables `-fmodules`.

## Integration Points
It integrates with clang-tidy's preprocessor callbacks, extension classification, `#include_next`, suggested replacement notes for `a`, `a.h`, `a.hpp`, and ignored-regex filtering.

## Risks
False positives can occur for projects that intentionally include `.c` or `.cpp` files for generated code or templates. Path and extension normalization are the sensitive behaviors.

## Test/Build Signals
Passing means suspicious implementation-file includes are diagnosed while normal header includes are accepted.
