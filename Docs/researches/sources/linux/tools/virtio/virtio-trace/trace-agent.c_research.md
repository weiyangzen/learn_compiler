# Research: sources/linux/tools/virtio/virtio-trace/trace-agent.c

## Purpose
Main program for collecting raw trace data from tracefs/debugfs per-CPU trace pipes.

## Important APIs/data structures
Implements CPU count discovery, size parsing, usage, agent lifecycle cleanup, and `main()` orchestration.

Observed top-level signals: `#define _GNU_SOURCE`, `#define PAGE_SIZE		(sysconf(_SC_PAGE_SIZE))`, `#define PIPE_DEF_BUFS		16`, `#define PIPE_MIN_SIZE		(PAGE_SIZE*PIPE_DEF_BUFS)`, `#define PIPE_MAX_SIZE		(1024*1024)`, `static int get_total_cpus(void)`, `static unsigned long parse_size(const char *arg)`, `static void usage(char const *prg)`, `static void agent_main_loop(struct agent_info *s)`, `static void agent_info_free(struct agent_info *s)`, `int main(int argc, char *argv[])`.

## Control flow
`main()` parses options, locates tracing paths, configures per-CPU reader threads and pipe sizes, starts workers, and runs the agent loop until termination.

## Dependencies
Uses libc, unistd, local `trace-agent.h`, and tracefs/debugfs files such as `trace_pipe_raw`.

## Integration points
Coordinates control and read/write helper modules into a complete trace collection tool.

## Risks
Requires tracing filesystem access and correct CPU counts; pipe sizing and raw trace format assumptions can fail on restricted systems.

## Test/build signals
Build the tool and run against a mounted tracefs/debugfs with readable per-CPU raw trace pipes.
