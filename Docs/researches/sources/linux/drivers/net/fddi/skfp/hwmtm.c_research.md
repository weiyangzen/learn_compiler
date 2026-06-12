# Research: sources/linux/drivers/net/fddi/skfp/hwmtm.c

## Purpose

`hwmtm.c` is the SKFP hardware module for FORMAC+/BMU tag-mode operation. It allocates and initializes descriptor memory, builds receive and transmit descriptor rings, handles adapter interrupts, processes received frames, prepares transmit fragments, manages SMT mbufs, and clears or repairs DMA descriptor queues during reset and stop paths.

It is the main bridge between Linux/OS driver glue and the portable SMT state machines.

## Important APIs/Data Structures

Important public entry points include:

- `mac_drv_check_space()` reports extra memory required for descriptor and optional mbuf storage.
- `mac_drv_init()` allocates descriptor memory and SMT mbuf pool storage.
- `init_driver_fplus()` sets FORMAC+ mode defaults.
- `init_fddi_driver()` initializes board/MAC state, SMT mbufs, queue pipes, descriptor rings, receive descriptors, and PLC state.
- `smt_get_mbuf()` and `smt_free_mbuf()` allocate and release SMT frame buffers with use-count protection.
- `mac_drv_repair_descr()` repairs descriptor ownership after BMU reset while hardware is stopped.
- `fddi_isr()` dispatches slow and fast adapter interrupts.
- `mac_drv_rx_mode()` adjusts special receive pass-through and hardware receive modes.
- `process_receive()` drains completed receive descriptors and classifies frames.
- `hwm_rx_frag()` posts receive fragments to the BMU.
- `mac_drv_clear_rx_queue()` and `mac_drv_clear_tx_queue()` clear descriptor queues after stop/isolate.
- `hwm_tx_init()` and `hwm_tx_frag()` prepare OS-originated transmit fragments.
- `smt_send_mbuf()` sends SMT mbufs to the LAN, local SMT path, or both.

The central data structures are `smc->hw.fp.rx_q`, `smc->hw.fp.tx_q`, `struct s_smt_fp_rxd`, `struct s_smt_fp_txd`, and `smc->os.hwm` fields for descriptor memory, mbuf pools, queued LLC receive mbufs, queued transmit mbufs, and temporary transmit state.

## Control Flow

Initialization flows from `mac_drv_init()` to `init_fddi_driver()`. Descriptor memory is allocated, aligned to a 16-byte boundary, split into receive, async transmit, and sync transmit rings, linked circularly by `init_descr_ring()`, and programmed into BMU descriptor-address registers. Receive descriptors are then filled by `mac_drv_fill_rxd()`, and PLC initialization is invoked.

Interrupt handling starts in `fddi_isr()`. It polls `GET_ISR() & ISR_MASK`, handles slow sources first, dispatching PLC interrupts, FORMAC status interrupts, timer interrupts, token monitor events, and hardware error panics. Fast transmit completion clears BMU IRQs, calls `mac_drv_clear_txd()`, and restarts LLC transmit. Fast receive completion calls `process_receive()`. After each loop, queued LLC receive mbufs are delivered through `smt_to_llc()`, and queued SMT events are dispatched through `ev_dispatcher()`.

Receive processing walks completed RxDs until it reaches an adapter-owned descriptor or an incomplete frame. It validates descriptor ownership, start/end markers, frame status, length, local-source suppression, and receive-mode filters. LLC frames are handed to `mac_drv_rx_complete()`. SMT and NSA frames are copied into `SMbuf`s, optionally duplicated to LLC depending on pass flags, and delivered to `smt_received_pack()`. Direct beacon frames can be passed to LLC or simply requeued. Bad frames are requeued and error counters are updated.

Transmit processing has two paths. OS-originated frames call `hwm_tx_init()` to choose queue/status and `hwm_tx_frag()` for each fragment. SMT-originated frames use `smt_send_mbuf()`, which inserts the frame-control byte, splits the mbuf across page boundaries, posts transmit descriptors, optionally queues the mbuf for local receive delivery, and later frees it from `mac_drv_clear_txd()`.

## Dependencies

This file includes `h/types.h`, `h/fddi.h`, `h/smc.h`, `h/supern_2.h`, and `h/skfbiinc.h`. It depends on hardware and OS callbacks declared as externs, including `mac_drv_get_space()`, `mac_drv_get_desc_mem()`, `mac_drv_fill_rxd()`, `mac_drv_virt2phys()`, `dma_master()`, `dma_complete()`, `mac_drv_rx_complete()`, `mac_drv_tx_complete()`, and interrupt helpers such as `plc1_irq()`, `mac1_irq()`, and `timer_irq()`.

It uses descriptor/control definitions from `supern_2.h`, board register and BMU constants from other SKFP headers, and SMT event delivery through `queue.c`.

## Integration Points

`hwmtm.c` integrates with:

- The OS-specific driver, which supplies DMA mapping, descriptor memory, RxD filling, skb completion, and reset/stop sequencing.
- The SMT core, which supplies mbuf consumers/producers, timers, and state-machine event dispatch.
- PCM/PLC and MAC interrupt handlers, which are called from the ISR.
- RMT and ECM indirectly, because receive, timer, and MAC interrupts generate events that update ring state.

The explicit state contract is that queue clear and descriptor repair functions require `smc->hw.hw_state == STOPPED`.

## Risks

Descriptor ownership and DMA synchronization are the highest-risk areas. Each RxD/TxD transition must pair `BMU_OWN` changes with `DRV_BUF_FLUSH()` and `dma_complete()` in the correct direction. Missing one can corrupt packets or leak DMA mappings.

Receive processing contains complex fragment recovery for missing start-of-frame bits and out-of-RxD detection. Incorrect fragment accounting can requeue the wrong descriptors or hand a partial frame up-stack.

`SMbuf` use counts are shared between LAN transmit completion and local loopback delivery. Mismanaging `sm_use_count` can double-free or leak mbufs.

The ISR mixes slow hardware events, fast BMU completions, queued LLC delivery, and SMT event dispatch. Reentrancy assumptions depend on interrupts being disabled by the caller.

## Test/Build Signals

Build signals include successful compilation with the active PCI/tag-mode configuration and no endian conversion warnings around descriptor fields.

Runtime validation should cover adapter initialization, descriptor ring wraparound, receive of LLC, SMT, NSA, and beacon frames, ring-down transmit suppression, local SMT loopback, TxD cleanup, RxD refill, interrupt storms, stop/reset queue clearing, and descriptor repair after BMU reset. Panic codes `HWM_E0001` through `HWM_E0013` are important failure signals.
