# Research: sources/linux/include/trace/events/error_report.h

## Purpose
This header defines a small `error_report` trace system that marks the end of diagnostic reports produced by kernel error detectors. It is intended to let tooling correlate printed reports with a traceable detector identity and pseudo-unique report ID.

## Important APIs/data structures
The file declares `enum error_detector` with `ERROR_DETECTOR_KFENCE`, `ERROR_DETECTOR_KASAN`, and `ERROR_DETECTOR_WARN`, protected by `__ERROR_REPORT_DECLARE_TRACE_ENUMS_ONCE_ONLY` so repeated inclusion does not redeclare it. The `error_detector_list` macro drives both `TRACE_DEFINE_ENUM()` declarations and symbolic printing. The event class `error_report_template` stores the detector enum and an `unsigned long id`; `error_report_end` is the concrete event.

## Control flow
The tracepoint contract is `TP_PROTO(enum error_detector error_detector, unsigned long id)`. On emission, `TP_fast_assign` copies the detector and ID into the ring-buffer entry, and `TP_printk` renders the detector name plus hexadecimal ID. The event is documented as occurring after the detector has finished printing the error report.

## Dependencies
The only direct include is `<linux/tracepoint.h>`. The header depends on trace enum registration, symbolic print helpers, and callers in KFENCE, KASAN, WARN, or future detector paths supplying meaningful IDs.

## Integration points
Error-reporting subsystems can call `trace_error_report_end()` after emitting their textual report. Observability tools can use the tracepoint to delimit multi-line console output and group events by detector and ID.

## Risks
The ID is pseudo-unique rather than globally unique; consumers should treat it as a correlation hint, not a stable object handle. Adding new detectors requires updating the enum and the `error_detector_list` consistently. Since the event fires after report printing, it cannot describe failures that prevent report completion.

## Test/build signals
Compilation validates enum and trace macro expansion. Runtime checks can trigger KFENCE, KASAN, or WARN reports with `error_report:error_report_end` enabled and verify that the detector string and ID appear. Adding detectors should include compile coverage for repeated inclusion because the enum guard is part of the contract.
