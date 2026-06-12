# Research: sources/linux/drivers/soc/apple/rtkit-crashlog.c

## Purpose
Parses and logs Apple RTKit crashlog buffers after a coprocessor crash.

## Important APIs/data structures
Defines FOURCC constants for crashlog header, string, version, mailbox, time, and register sections. Structures model the crashlog header, mailbox history entries, and ARM register dump. The exported-to-internal function is `apple_rtkit_crashlog_dump()`.

## Control flow
`apple_rtkit_crashlog_dump()` validates the top-level header and size, then iterates sections. Known section handlers log strings, version, crash time, mailbox history, or exception registers. Unknown sections produce warnings; a header section acts as a footer/end marker.

## Dependencies
Depends on RTKit internal state for `rtk->dev`, Linux logging helpers, memory operations, and ARM PSR mode constants with fallback definitions for non-ARM64 compile tests.

## Integration points
Called by `rtkit.c` after crashlog shared memory is copied into a shadow buffer. The output is emitted to kernel logs and client crash callbacks get the same crash buffer separately.

## Risks
Parsing trusts section sizes enough to advance `offset += section_size`; malformed firmware buffers could lead to confusing logs or insufficient bounds checking around section payloads. The function is diagnostic and does not recover the coprocessor.

## Test/build signals
Build signal is successful linkage into `apple-rtkit.o`. Runtime signals are detailed `RTKit:` warning logs when a coprocessor crash occurs or a synthetic crashlog is supplied.
