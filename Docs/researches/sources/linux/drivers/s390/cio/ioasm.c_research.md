# Research: sources/linux/drivers/s390/cio/ioasm.c

## Purpose
`ioasm.c` wraps s390 channel-subsystem instructions in C functions with condition-code translation, exception handling where needed, and tracepoint emission.

## Important APIs and Data Structures
- Provides `stsch()`, `msch()`, `tsch()`, `ssch()`, `csch()`, `tpi()`, `chsc()`, `rsch()`, `hsch()`, `xsch()`, and `stcrw()`.
- Uses `struct subchannel_id`, `struct schib`, `struct irb`, `union orb`, `struct tpi_info`, and `struct crw`.
- Exports selected core instructions such as `stsch`, `ssch`, `csch`, `chsc`, and `hsch`.

## Control Flow
- Each public wrapper calls a static inline assembly helper, transforms the condition code, emits the corresponding `trace_s390_cio_*` tracepoint, and returns the condition code or `-EIO` on trapped exceptions.
- `chsc()` treats the operand as a 4 KB block and traces request/response data.
- `stcrw()` can return injected CRWs when `CONFIG_CIO_INJECT` enables the static branch.

## Dependencies
- Depends on s390 inline assembly macros (`CC_IPM`, `CC_OUT`, `CC_TRANSFORM`, exception tables), trace definitions in `trace.h`, ORB and CIO headers, and optional CIO injection support.

## Integration Points
- Higher-level CIO operations call these wrappers to interact with hardware.
- Tracepoints exported by `trace.c` depend on wrapper emission.
- EADM, QDIO, device FSM/status, and CSS code all rely on these instruction wrappers.

## Risks
- Register constraints, clobber lists, and memory barriers must exactly match instruction semantics.
- Some helpers with an `exception` local still return transformed condition code rather than checking `exception`; this should be reviewed against architecture expectations for `ssch`.
- `tpi()` traces either caller-provided or lowcore data, so invalid pointers or unexpected condition codes affect trace content.

## Test/Build Signals
- Build requires s390 architecture support and tracepoint definitions.
- Runtime signals are trace events for every channel instruction and CIO injection behavior for `stcrw()`.
- Tests should verify condition-code mappings, exception table behavior, tracepoint payloads, and instruction users under absent/busy/not-operational subchannels.
