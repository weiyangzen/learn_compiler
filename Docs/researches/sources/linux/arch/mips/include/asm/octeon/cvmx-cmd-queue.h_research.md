# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-cmd-queue.h

## Purpose
This header implements the generic chained command-queue layer used by multiple Octeon hardware engines such as PKO, ZIP, DFA, RAID, and DMA. It abstracts queue state, fair locking, buffer rollover, and command-word writes while leaving hardware-specific submission details to wrapper code.

## Important APIs/Data Structures
- Queue ID model: `cvmx_cmd_queue_id_t` plus helpers like `CVMX_CMD_QUEUE_PKO(queue)` and `CVMX_CMD_QUEUE_DMA(queue)`.
- Result codes: `cvmx_cmd_queue_result_t`.
- Queue state: `__cvmx_cmd_queue_state_t` and the global shared `__cvmx_cmd_queue_all_state_t`.
- External APIs: `cvmx_cmd_queue_initialize`, `cvmx_cmd_queue_shutdown`, `cvmx_cmd_queue_length`, and `cvmx_cmd_queue_buffer`.
- Inline internals: `__cvmx_cmd_queue_get_index`, `__cvmx_cmd_queue_lock`, `__cvmx_cmd_queue_unlock`, `__cvmx_cmd_queue_get_state`, `cvmx_cmd_queue_write`, `cvmx_cmd_queue_write2`, and `cvmx_cmd_queue_write3`.

## Control Flow
The core flow is: map a logical queue ID into a shared-state slot, optionally acquire a fair ticket lock using `ll/sc`, enforce the optional maximum-depth guard, write command words into the current buffer if space remains, or allocate a fresh FPA buffer and chain it if the current buffer is full, then release the lock with a write barrier. The fixed-size `write2` and `write3` variants inline the common two- and three-word paths for performance.

## Dependencies
- Includes `<linux/prefetch.h>`, `<asm/compiler.h>`, and `<asm/octeon/cvmx-fpa.h>`.
- Depends on an external shared-state pointer `__cvmx_cmd_queue_state_ptr`.
- Relies on `cvmx_fpa_alloc`, `cvmx_phys_to_ptr`, `cvmx_ptr_to_phys`, and `CVMX_SYNCWS`.
- The lock path uses Octeon/MIPS inline assembly and assumes queue families expose at most 256 queues in the current indexing scheme.

## Integration Points
- Hardware-specific queue wrappers for PKO, ZIP, DFA, RAID, and DMA layer their own command formatting and CSR doorbells on top of this file.
- Queue state is intended to live in a bootmem named block (`"cvmx_cmd_queues"`), so bootmem and FPA subsystems are both upstream dependencies.
- Performance-sensitive SMP code relies on the ticket lock design and queue layout to reduce cache-line contention.

## Risks
- The comment explicitly warns that `__cvmx_cmd_queue_get_index()` only works for devices with 256 queues or fewer.
- Disabling internal locking is safe only when exclusivity is enforced externally.
- Queue rollover fails hard with `CVMX_CMD_QUEUE_NO_MEMORY` when the backing FPA pool is empty.
- This file only manipulates the software queue; forgetting the hardware-specific submit step elsewhere can leave commands stranded.

## Test/Build Signals
- Build signal is successful compilation on MIPS/Octeon with the inline assembly accepted.
- Strong runtime signals are queue stress tests that exercise contention, buffer rollover, and FPA exhaustion, plus verification that wrappers see commands in hardware after writes complete.
