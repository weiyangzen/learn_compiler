# Research: sources/linux/drivers/infiniband/hw/efa/efa_com.c

## Purpose
`efa_com.c` implements the low-level EFA communication layer: MMIO register reads, admin submission/completion queues, asynchronous event queue setup and dispatch, admin command execution, device version/DMA/reset helpers, and event queue create/destroy/interrupt handling.

## Important APIs/Data Structures
- `struct efa_comp_ctx` tracks one outstanding admin command, completion storage, command ID/opcode, status, and wait completion.
- `efa_com_mmio_reg_read_init()`, `efa_com_reg_read32()`, and `efa_com_mmio_reg_read_destroy()` implement read-less MMIO register access through a DMA response buffer and sequence IDs.
- `efa_com_admin_init()` and `efa_com_admin_destroy()` allocate and configure AQ, ACQ, AENQ, completion contexts, timeouts, and queue state bits.
- `efa_com_cmd_exec()` is the synchronous admin command API used by higher-level command wrappers.
- `efa_com_admin_q_comp_intr_handler()`, `efa_com_aenq_intr_handler()`, and `efa_com_eq_comp_intr_handler()` process admin completions, async events, and completion EQEs.
- `efa_com_validate_version()`, `efa_com_get_dma_width()`, and `efa_com_dev_reset()` validate and manage device-level capabilities.
- `efa_com_eq_init()` and `efa_com_eq_destroy()` create/destroy completion event queues through admin commands.

## Control Flow
Admin init checks device readiness with a read-less MMIO register read, initializes completion contexts and semaphores, allocates coherent AQ/ACQ rings, unmasks admin completion interrupts, initializes AENQ, reads timeout capabilities, and marks the admin queue running. Command execution takes an available-command semaphore, allocates a completion context, composes a command ID from context ID and SQ producer entropy, copies the command into the AQ ring under lock, advances phase/producer state, rings the AQ doorbell, then waits in polling or interrupt mode. Completion processing scans ACQ entries while phase matches, validates command ID/status, copies completion data into the user buffer, completes waiters when not polling, and advances CQ/SQ consumer counters. AENQ and EQ handlers scan phase-valid entries, dispatch callbacks, advance consumer counters, and ring consumer/arm doorbells.

## Dependencies
The file depends on `efa_com.h`, EFA register definitions, admin descriptor and command definitions, DMA coherent memory, spinlocks, semaphores, completions, jiffies timeouts, MMIO `readl`/`writel` style access, and RDMA device logging helpers.

## Integration Points
Higher-level EFA command wrappers and verbs code call `efa_com_cmd_exec()` for all firmware commands. Probe/main code calls MMIO init, version validation, DMA width detection, reset, and admin init/destroy. MSI-X interrupt handlers call the admin, AENQ, and EQ completion handlers. CQ interrupt routing depends on EQ callbacks registered via `efa_com_eq_init()`.

## Risks
On admin completion timeout, the code clears the running bit, effectively closing the admin queue until higher-level recovery. Completion context allocation assumes the semaphore prevents pool underflow and that context status is unused. Phase-bit validation and `dma_rmb()` ordering are critical for DMA ring correctness. Reset clears the MMIO read response address and must restore it immediately. Error paths in admin init must free all partially allocated coherent/devm resources without double-freeing later destroy paths.

## Test/Build Signals
Build signals include successful compilation against register/admin macros. Runtime signals include probe-time MMIO read success, version and DMA width validation, admin command success/failure/timeout behavior in both polling and interrupt modes, AENQ keep-alive/fatal/warning dispatch, EQ create/destroy and completion callback delivery, and reset completion with timeout capability refresh. Fault tests should cover missing MSI-X completion, malformed command ID, and device-not-ready init.
