# Research: sources/linux/drivers/hv/mshv_root.h

## Purpose
This is the main private header for the MSHV root partition driver. It defines partition, VP, memory-region, IRQ routing, SynIC, root-driver, and port-table state, plus the cross-file APIs used by the root module, hypercall helpers, SynIC handler, eventfd code, region manager, debugfs, and IRQ routing.

## Important APIs/Data Structures
- Version and sizing constants include `MSHV_HV_MIN_VERSION`, `MSHV_HV_MAX_VERSION`, `MSHV_MAX_VPS`, and `MSHV_PIN_PAGES_BATCH_SIZE`.
- `struct mshv_vp` stores VP index, partition pointer, state pages, stats pages, run flags, signal count, and wait queue.
- `struct mshv_partition` stores device context, partition ID/refcount, memory regions, VP array, IRQ/SRCU state, async hypercall completion, eventfd lists, routing table, isolation state, initialization state, and debugfs dentries.
- `struct mshv_mem_region`, `struct mshv_guest_irq_ent`, `struct mshv_girq_routing_table`, `struct hv_synic_pages`, `struct mshv_root`, and `struct port_table_info` define shared subsystem state.
- Prototypes cover routing, port IDs, doorbells, SynIC, partition refs, hypercalls, debugfs, and region management.

## Control Flow
This header does not implement runtime flow, but it defines the ownership graph: `/dev/mshv` creates `mshv_partition`, partitions own VPs, memory regions, IRQ routing, eventfd lists, and stats dentries, while VPs own mapped hypervisor state pages and run wait queues. Refcounts and RCU/SRCU declarations support lookup from interrupt context and teardown from fd release.

## Dependencies
The file depends on Linux spinlocks, mutexes, semaphores, scheduler/wait APIs, SRCU, hashtables, device logging, MMU notifier APIs, UAPI `linux/mshv.h`, and local trace definitions in `mshv_trace.h`.

## Integration Points
Every MSHV implementation file in this subset includes or depends on this header. `mshv_root_main.c` owns partition/VP lifecycle. `mshv_root_hv_call.c` implements hypercall prototypes. `mshv_synic.c` uses partition lookup, port info, and SynIC page state. `mshv_eventfd.c`, `mshv_irq.c`, `mshv_regions.c`, and `mshv_debugfs.c` operate on the structures defined here.

## Risks
This file fixes shared ABI and locking assumptions. Changing structure fields can break interrupt-time lookups, fd lifetime, debugfs cleanup, or eventfd routing. `pt_vp_array` is directly indexed by several paths, so `MSHV_MAX_VPS` bounds and VP lifetime rules matter. Debugfs stubs must remain behaviorally equivalent when `CONFIG_DEBUG_FS` is off.

## Test/Build Signals
Compile-time signals include the `HV_HYP_PAGE_SIZE == MSHV_HV_PAGE_SIZE` static assertion and config-dependent debugfs stubs. Runtime signals include correct partition refcount teardown, RCU partition lookup from SynIC, successful hypercall helper linkage, and correct module behavior across x86_64/arm64 conditionals.
