# Research: sources/linux/drivers/dma/bestcomm/bestcomm.c

## Purpose
This file implements the MPC52xx BestComm core engine driver. It initializes the shared SRAM-backed task infrastructure, exposes generic task allocation/image-loading APIs, maps the BestComm register block, and registers the platform driver that brings the engine online.

## Important APIs/data structures
- Global `struct bcom_engine *bcom_eng`: singleton engine state exported for helper modules.
- `bcom_task_alloc()` / `bcom_task_free()`: generic task lifecycle APIs allocating task IDs, IRQs, SRAM-backed BD rings, and per-task private storage.
- `bcom_load_image()`: validates and copies a task microcode image into SRAM, including descriptors, vars, and incs.
- `bcom_set_initiator()`: updates both task control register initiator bits and DRD descriptors in the loaded microcode.
- `bcom_enable()` / `bcom_disable()`: simple task enable/disable wrappers.
- `bcom_engine_init()` / `bcom_engine_cleanup()`: allocate engine-global SRAM regions (TDT/context/var/FDT), initialize task descriptors, and seed function descriptor table entries.
- `mpc52xx_bcom_probe()` / `mpc52xx_bcom_remove()`: platform probe/remove paths.

## Control flow
- `mpc52xx_bcom_probe()` locates the SRAM node from a separate OF match table, initializes the SRAM allocator, allocates the singleton engine struct, maps the SDMA register block, and calls `bcom_engine_init()`.
- `bcom_engine_init()` allocates SRAM regions for the task descriptor table, contexts, vars/incs, and function descriptor table; clears them; copies hardcoded EU#3 FDT operation entries; initializes each task’s context/var/FDT pointers; programs `taskBar`; sets the always-initiator priority; conditionally disables prefetch on the original MPC5200; and initializes the engine spinlock.
- `bcom_task_alloc()` finds a free task slot by abusing `tdt[i].stop` as an in-use marker, allocates software task state, maps the task IRQ from OF, and optionally allocates cookie storage plus SRAM BD space.
- `bcom_load_image()` validates header magic and task index, allocates descriptor SRAM for first load, then zeroes and copies descriptor/VAR/INC sections into the task’s SRAM regions.
- `bcom_set_initiator()` updates both the task control register initiator and every eligible DRD descriptor in the loaded microcode, working around documented hardware behavior.
- `mpc52xx_bcom_remove()` reverses engine init, cleans SRAM, unmaps registers, drops the OF node reference, and frees the singleton state.

## Dependencies
- OF platform infrastructure, OF address/IRQ helpers, PPC MPC52xx register definitions, and the separate SRAM allocator in `sram.c`.
- BestComm public and private headers, which define SRAM layout helpers, descriptor parsing macros, and register accessors.
- `PPC_LIB_RHEAP` indirectly through the SRAM allocator.

## Integration points
- Platform driver name `bestcomm-core` matches `fsl,mpc5200-bestcomm` and `mpc5200-bestcomm`.
- Exports generic GPL symbols used by task-family helpers in `ata.c`, `fec.c`, and `gen_bd.c`.
- Owns the central register block and the singleton `bcom_eng` state that all task helpers share.
- Uses a distinct SRAM OF node (`fsl,mpc5200-sram` / `mpc5200-sram`) rather than embedding SRAM ownership into the BestComm device node.

## Risks
- The singleton/global design means the whole stack assumes only one engine instance.
- `bcom_task_alloc()` uses `tdt[i].stop` as a software reservation marker, which is fragile and tightly coupled to the engine’s representation of unused tasks.
- `bcom_set_initiator()` rewrites live microcode descriptors based on parser macros; incorrect descriptor interpretation would break task execution.
- Failure paths depend on careful cleanup of SRAM allocations, mapped IRQs, and singleton state.

## Test/build signals
- Uses `subsys_initcall`, signaling the engine must initialize early enough for dependent drivers.
- Probe prints success/failure messages including the mapped engine base address.
- The OF match tables for SRAM and the BestComm engine are concrete bring-up indicators.
