# Research: sources/linux/kernel/irq/matrix.c

## Purpose
`matrix.c` implements a per-CPU bitmap allocator for interrupt vectors or similar IRQ resources. It tracks system-reserved bits, regular allocations, managed interrupt reservations, online CPU availability, and debug snapshots.

## Important APIs/Data Structures
- `struct irq_matrix` stores global allocator geometry, available/reserved/allocated counters, per-CPU maps, a system bitmap, and scratch bitmap space.
- `struct cpumap` stores per-CPU availability, allocation counts, managed reservation counts, online/initialized state, and allocation bitmaps.
- Allocation APIs include `irq_alloc_matrix()`, `irq_matrix_alloc()`, `irq_matrix_alloc_managed()`, `irq_matrix_assign()`, and `irq_matrix_assign_system()`.
- Reservation and lifecycle APIs include `irq_matrix_online()`, `irq_matrix_offline()`, `irq_matrix_reserve()`, `irq_matrix_remove_reserved()`, `irq_matrix_reserve_managed()`, `irq_matrix_remove_managed()`, and `irq_matrix_free()`.
- Query/debug APIs include `irq_matrix_available()`, `irq_matrix_reserved()`, `irq_matrix_allocated()`, and `irq_matrix_debug_show()`.

## Control Flow
Initialization allocates the matrix and per-CPU flexible bitmap storage, splitting each CPU map into regular and managed bitmaps. A CPU coming online initializes local availability once, subtracting managed reservations and system bits, then contributes to global availability. Regular allocation chooses the online CPU with the most availability, finds a zero area excluding managed, system, and allocated bits, marks it allocated, updates counters, and optionally consumes a global reservation. Managed allocation reserves candidate bits across a CPU mask first, then allocates an unallocated managed bit on the online CPU with the fewest managed allocations. Freeing clears the bit, updates per-CPU and global counters, and treats managed frees differently because managed reservations remain unavailable until removed.

## Dependencies
The allocator depends on bitmap helpers, per-CPU allocation, CPU masks and hotplug state, seq_file debug output, and IRQ matrix tracepoints. It intentionally leaves external locking to callers; the file itself does not define a top-level matrix lock.

## Integration Points
Architecture vector allocators use this code to reserve fixed vectors, allocate vectors for normal IRQs, account for managed interrupts, and handle CPU online/offline transitions. Debugfs consumers can call `irq_matrix_debug_show()` to display allocator state alongside architecture IRQ debug information.

## Risks
Counter correctness is fragile because online/offline state, managed reservations, and normal allocations update different global and per-CPU counters. `irq_matrix_assign_system()` uses `BUG_ON()` for invalid early-system vector state, so misuse can crash the system. Managed allocation assumes reserved managed bits exist before allocation; removing managed reservations while allocated bits remain produces warnings and accounting inconsistencies. The lack of internal locking means callers must serialize matrix mutation.

## Test/Build Signals
Build coverage requires generic IRQ matrix users and tracepoint generation. Runtime signals include no `WARN_ON_ONCE()` from freeing unallocated bits or removing allocated managed reservations, stable global available/reserved counters during CPU hotplug, successful vector allocation under load, and coherent `irq_matrix_debug_show()` output for online CPUs.
