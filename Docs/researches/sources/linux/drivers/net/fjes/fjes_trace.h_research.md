# Research: sources/linux/drivers/net/fjes/fjes_trace.h

## Purpose

This header declares the fjes tracepoint set. It describes trace events for hardware command issuance, endpoint buffer registration/unregistration, debug tracing commands, and IRQ stop/txrx-stop state transitions.

## Important APIs/Data Structures

- `TRACE_SYSTEM fjes` names the trace event subsystem.
- Command tracepoints include `fjes_hw_issue_request_command`, `fjes_hw_request_info`, request-info errors, register/unregister buffer request/response/error events, and start/stop debug events.
- IRQ tracepoints include `fjes_txrx_stop_req_irq_pre`, `fjes_txrx_stop_req_irq_post`, `fjes_stop_req_irq_pre`, and `fjes_stop_req_irq_post`.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation at `../../drivers/net/fjes/fjes_trace`.
- Event payloads reference `union REG_CR`, `union REG_CS`, `union fjes_device_command_req`, `union fjes_device_command_res`, `struct ep_share_mem_info`, `struct fjes_hw`, and `enum ep_partner_status`.

## Control Flow

- The header is included normally by driver C files to declare static trace call sites.
- It is included by `fjes_trace.c` after `CREATE_TRACE_POINTS` to generate tracepoint definitions.
- Each `TRACE_EVENT` defines a prototype, argument list, ring-buffer fields, fast assignment logic, and formatted print string.
- Dynamic arrays in `fjes_hw_request_info` capture per-endpoint zone and status data based on `hw->max_epid`.

## Dependencies

- Linux tracepoint infrastructure and trace event macros.
- Hardware/register structures from `fjes_hw.h` and `fjes_regs.h`, which must be visible before this header's event prototypes are expanded.
- `vmalloc_to_page`, `page_to_phys`, and `offset_in_page` are used in trace assignment for buffer physical addresses.

## Integration Points

- `fjes_hw.c` calls the hardware command, buffer, and debug tracepoints around firmware command execution and error handling.
- `fjes_main.c` calls stop/txrx-stop tracepoints before and after IRQ state transitions.
- `fjes_trace.c` is the single definition unit.
- Kernel tracing tools consume the formatted events for debugging endpoint sharing and command protocol failures.

## Risks

- Tracepoint assignments dereference live hardware and buffer structures; callers must only trace when those pointers and buffers are valid.
- The request-info trace copies `hw->max_epid` status bytes from the response buffer, so a wrong max endpoint value or malformed response can distort trace output.
- Physical-address tracing of vmalloc buffers assumes the buffer pointer is valid and page-backed.
- Formatting and field choices become a debugging ABI; removing fields can reduce observability for command and endpoint-stop issues.

## Test/Build Signals

- Build signal: including this header from both declaration and definition contexts must not produce duplicate definitions; `TRACE_HEADER_MULTI_READ` guard behavior is essential.
- Runtime signal: enabling `events/fjes/*` should show command status, response lengths/codes, endpoint zones/status, and stop-request bitfields.
- Diagnostic signal: command timeouts or invalid responses should pair normal command trace events with matching `*_err` events.
- Failure signal: tracepoint build errors, invalid dynamic array lengths, or crashes while tracing indicate mismatches with hardware structure lifetimes or layouts.
