# Research: sources/linux/arch/s390/include/asm/trace/zcrypt.h

## Purpose

Defines s390 tracepoint metadata for the `zcrypt` subsystem so producers can emit structured trace records without open-coding field layouts.

## Important APIs/Data Structures

- Key macros/constants: `TRACE_SYSTEM`, `_TRACE_S390_ZCRYPT_H`, `TP_ICARSAMODEXPO`, `TP_ICARSACRT`, `TB_ZSECSENDCPRB`, `TP_ZSENDEP11CPRB`, `TP_HWRNGCPRB`, `show_zcrypt_tp_type(type)`, ....
- Direct dependencies pulled into the interface: `<linux/tracepoint.h>`, `<trace/define_trace.h>`.

## Control Flow

Control flow is event-driven. Producers include this header, populate the tracepoint arguments described by the `TRACE_EVENT`/`DECLARE_EVENT_CLASS` macros, and let the trace infrastructure expand the macros into probe registration, filtering, and ring-buffer recording code.

## Dependencies

It directly depends on `<linux/tracepoint.h>`, `<trace/define_trace.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Its hard dependency is the tracepoint macro framework, which expands this declarative description into generated tracing code during compilation.

## Integration Points

It plugs into the generic tracepoint infrastructure through `trace/define_trace.h` and gives the relevant s390 subsystem a standardized event schema that tracing consumers can subscribe to.

## Risks

Tracepoint field changes affect tooling expectations and should preserve event meaning while keeping overhead low on hot paths.

## Test/Build Signals

Compilation has to pass the tracepoint macro expansion stage, and runtime validation comes from seeing well-formed events with the declared fields in tracing output. The source itself is 127 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
