# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-cmd-queue.c

## Purpose
Provides shared command-queue state management for hardware blocks such as PKO and DMA engines. The file owns queue initialization, queue buffer acquisition, queue shutdown, and basic queue depth introspection.

## Important APIs/Data Structures
- `__cvmx_cmd_queue_all_state_t *__cvmx_cmd_queue_state_ptr`: global bootmem-backed queue state exported for other code.
- `__cvmx_cmd_queue_init_state_ptr()`: lazy allocator/locator for the global queue state block named `"cvmx_cmd_queues"`.
- `cvmx_cmd_queue_initialize()`: validates queue parameters, allocates the first FPA buffer, and seeds per-queue state.
- `cvmx_cmd_queue_shutdown()`, `cvmx_cmd_queue_length()`, and `cvmx_cmd_queue_buffer()` provide teardown, hardware depth inspection, and buffer access.

## Control Flow
The first queue operation triggers `__cvmx_cmd_queue_init_state_ptr()`, which either allocates a named bootmem block or reattaches to one created earlier. `cvmx_cmd_queue_initialize()` then resolves a queue-local state record, validates `max_depth`, FPA pool number, and buffer size, detects reinitialization mismatches, checks that FPA is enabled, allocates one output buffer, and writes queue metadata including `base_ptr_div128`. Shutdown first rejects nonempty queues, then frees the initial buffer back to FPA and clears the base pointer. Queue-length reads branch by queue class: PKO uses debug doorbell CSRs, DMA queues read `CVMX_PEXP_NPEI_DMAX_COUNTS`, and unsupported queue types currently return zero.

## Dependencies
Depends on bootmem allocation helpers, FPA allocation/free routines, CSR accessors, queue-id helpers/macros from `cvmx-cmd-queue.h`, and model-specific register definitions from PKO and NPEI/PEXP headers.

## Integration Points
PKO configuration code consumes this layer to provision command buffers and retrieve the backing buffer physical address programmed into hardware. The file also honors `octeon_reserve32_memory`, letting queue state live in the reserved 32-bit memory window when required.

## Risks
The code assumes the named bootmem block layout is stable across users. Queue-length handling is incomplete for ZIP/DFA/RAID. Shutdown correctness depends on hardware already being quiesced; otherwise the freed command buffer can still be referenced. The comments also note a missing atomic lock around PKO read-index access.

## Test/Build Signals
Key runtime signals are `CVMX_CMD_QUEUE_*` status codes and explicit `cvmx_dprintf()` failures for memory, mismatched reinitialization, or disabled FPA. Successful build/runtime integration is also implied when exported `__cvmx_cmd_queue_state_ptr` resolves and queue buffers are non-`NULL`.
