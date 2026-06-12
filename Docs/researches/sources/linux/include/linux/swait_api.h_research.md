# Research: sources/linux/include/linux/swait_api.h

## Purpose
This header is a compatibility include that exposes the simple wait queue API by including `linux/swait.h`.

## Important APIs/Data Structures
It does not define independent APIs or data structures. All visible declarations come from `struct swait_queue_head`, `struct swait_queue`, wake helpers, prepare/finish helpers, and wait macros in `swait.h`.

## Control Flow
There is no runtime control flow in this file. At preprocessing time it delegates entirely to `linux/swait.h`, making this include path equivalent for consumers.

## Dependencies
The only dependency is `linux/swait.h`. Any downstream dependencies are inherited from that header, including list handling, raw spinlocks, wait helpers, and scheduler state definitions.

## Integration Points
This file preserves an include name for code that expects `swait_api.h` while centralizing the implementation in `swait.h`.

## Risks
Because it is just an include, risks are limited to include-order and compatibility expectations. Any semantic risks, such as simple wait queue memory-barrier rules or exclusive-wait limitations, belong to the inherited `swait.h` API.

## Test/Build Signals
The main build signal is that translation units including `linux/swait_api.h` still see the complete simple wait queue API. A preprocessor or compile-only test can confirm it remains a transparent wrapper.
