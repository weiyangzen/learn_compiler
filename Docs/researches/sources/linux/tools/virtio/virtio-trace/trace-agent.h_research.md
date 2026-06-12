# Research: sources/linux/tools/virtio/virtio-trace/trace-agent.h

## Purpose
Shared definitions for the virtio trace agent programs.

## Important APIs/data structures
Defines `MAX_CPUS`, pipe sizing defaults, logging macros, and structures shared by control and read/write threads.

Observed top-level signals: `#define __TRACE_AGENT_H__`, `#define MAX_CPUS	256`, `#define PIPE_INIT       (1024*1024)`, `#define pr_err(format, ...) fprintf(stderr, format, ## __VA_ARGS__)`, `#define pr_info(format, ...) fprintf(stdout, format, ## __VA_ARGS__)`.

## Control flow
Included by all trace-agent C files to share thread metadata and function declarations.

## Dependencies
Uses pthread and boolean headers.

## Integration points
Defines the local ABI between trace-agent main, control, and read/write modules.

## Risks
Structure changes must stay synchronized across all trace-agent translation units.

## Test/build signals
All trace-agent objects compiling together validates this header.
