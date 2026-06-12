# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/sanitizer_specific.h

## Purpose
provides shared test declarations/helpers for `sanitizer_common` tests

## Important APIs/Data Structures
Local functions/classes: `check_mem_is_good(void *p, size_t s)`, `make_mem_good(void *p, size_t s)`, `make_mem_bad(void *p, size_t s)`. Macros/constants: `__SANITIZER_COMMON_SANITIZER_SPECIFIC_H__`, `__has_feature`. Primary headers/imports shape the API surface: `<sanitizer/lsan_interface.h>`, `<sanitizer/msan_interface.h>`, `<sanitizer/asan_interface.h>`, `<stdlib.h>`, `<sanitizer/hwasan_interface.h>`, `<stdlib.h>`.

## Control Flow
Defined entry/helper units include `check_mem_is_good(void *p, size_t s)`, `make_mem_good(void *p, size_t s)`, `make_mem_bad(void *p, size_t s)`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
direct includes/imports: `<sanitizer/lsan_interface.h>`, `<sanitizer/msan_interface.h>`, `<sanitizer/asan_interface.h>`, `<stdlib.h>`, `<sanitizer/hwasan_interface.h>`, `<stdlib.h>`.

## Integration Points
This header is shared by neighboring tests and must remain compatible with multiple sanitizer configurations.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 64 lines, 2070 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
