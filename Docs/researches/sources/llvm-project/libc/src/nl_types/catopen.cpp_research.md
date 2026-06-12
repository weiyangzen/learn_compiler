# Research: sources/llvm-project/libc/src/nl_types/catopen.cpp

## Purpose
This file implements LLVM libc's `catopen` message-catalog entrypoint. The visible implementation is a placeholder surface that preserves ABI behavior while catalog support is not implemented.

## Important APIs/Data Structures
Important API is `LLVM_LIBC_FUNCTION(nl_catd, catopen, ([[maybe_unused]] const char *name,
                    [[maybe_unused]] int flag))`. Key data is `nl_catd` for catalog descriptors and message/set identifiers or fallback message pointers depending on the function.

## Control Flow
Control flow ignores the catalog name and flag, sets `libc_errno = EINVAL`, and returns `(nl_catd)-1` to signal failure.

## Dependencies
Direct includes: `src/nl_types/catopen.h`, `include/llvm-libc-types/nl_catd.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`. Dependencies include config/common support and, for `catopen`, libc errno plus the `nl_catd` type header.

## Integration Points
`nl_types/CMakeLists.txt` registers `catopen`, `catclose`, and `catgets` as entrypoint objects and attaches the `nl_catd` type dependency.

## Risks
The main risk is incomplete functionality: callers receive fallback/error behavior rather than real catalog lookup. Error consistency is also uneven because only `catopen` sets `libc_errno`.

## Test/Build Signals
Build signal is successful entrypoint compilation. Test signal should assert the current placeholder contract and should be revisited when real message catalog parsing lands.

