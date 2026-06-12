# Research: sources/linux/tools/dma/dma_map_benchmark.c

## Purpose

`dma_map_benchmark.c` is a command-line frontend for the kernel DMA mapping benchmark debugfs interface. It validates benchmark parameters, issues the `DMA_MAP_BENCHMARK` ioctl, and prints map/unmap latency statistics.

## Important APIs and Data Structures

- `struct map_benchmark map` is the UAPI request/response object filled before the ioctl and updated by the kernel.
- `DMA_MAP_BENCHMARK`, `DMA_MAP_MAX_THREADS`, `DMA_MAP_MAX_SECONDS`, `DMA_MAP_MAX_TRANS_DELAY`, and mode/direction constants come from `<linux/map_benchmark.h>`.
- Command-line options: `-t` threads, `-s` seconds, `-n` NUMA node, `-b` DMA mask bits, `-d` direction, `-x` transfer delay, `-g` granule, and `-m` map mode.
- `directions[]` and `mode[]` convert enum-like values into output text.

## Control Flow

`main()` initializes defaults, parses options with `getopt()`, validates ranges against UAPI limits, opens `/sys/kernel/debug/dma_map_benchmark`, fills `struct map_benchmark`, calls `ioctl(fd, DMA_MAP_BENCHMARK, &map)`, and prints average and standard-deviation latency values converted from 100 ns units to microseconds.

## Dependencies

The tool depends on debugfs being mounted, a kernel exposing `/sys/kernel/debug/dma_map_benchmark`, and UAPI definitions from `linux/map_benchmark.h`. It uses libc file, option, and ioctl APIs.

## Integration Points

The only kernel integration is the debugfs file and its ioctl contract. The build integrates through `tools/dma/Makefile`, which symlinks the needed UAPI header into the tools include directory.

## Risks

The program uses `atoi()` without detailed parse validation, so malformed numeric arguments collapse to zero and then fail only via range checks. `directions[dir]` assumes the UAPI direction values are dense indexes matching the local array. Running requires privileges and a compatible kernel benchmark module/configuration.

## Test and Build Signals

Build success confirms the UAPI header and ioctl constants are visible. Runtime success prints three lines: benchmark configuration, map latency, and unmap latency. Failures appear as validation messages, `open` errors for missing debugfs support, or `ioctl` errors from the kernel benchmark path.
