# Research: sources/linux/include/trace/events/mce.h

## Purpose
`mce.h` defines machine check exception record tracing for x86 MCE data.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mce`.
- Trace events: `mce_record`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `mce_record` captures MCG/status/address/misc/syndrome/IPID/IP/TSC/PPIN fields, socket/APIC ids, CPU/vendor, bank, finished flag, and severity.

## Control flow
MCE handling code emits the event when a machine check record is collected or processed.

## Dependencies
- Direct includes: `linux/ktime.h`, `linux/tracepoint.h`, `asm/mce.h`, `trace/define_trace.h`
- Includes `linux/ktime.h`, `linux/tracepoint.h`, and `asm/mce.h`; depends on architecture MCE record layout.

## Integration points
Used by RAS tooling to capture hardware error records through tracing alongside printk/EDAC paths.

## Risks
Fields are architecture-specific and may contain privileged hardware identifiers; severity interpretation follows x86 MCE logic.

## Test/build signals
Build signal is x86 MCE tracepoint compatibility; runtime signal is `events/mce/mce_record` on injected or real machine checks.
