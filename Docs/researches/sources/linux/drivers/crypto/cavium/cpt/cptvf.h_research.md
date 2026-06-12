# Research: sources/linux/drivers/crypto/cavium/cpt/cptvf.h

## Purpose
- Declares the CPT VF runtime state, queue structures, interrupt constants, and the exported VF-side service APIs used across the VF driver and crypto submission path.

## Important APIs/Data Structures
- `struct command_chunk`, `struct command_queue`, and `struct command_qinfo` describe the DMA-backed circular instruction queue.
- `struct pending_entry`, `struct pending_queue`, and `struct pending_qinfo` track outstanding asynchronous completions.
- `struct cpt_vf` holds PCI/BAR pointers, queue state, VF identity/group/type, IRQ affinity masks, and mailbox ACK state.
- Exports mailbox helpers, crypto registration hooks, `vq_post_process()`, and `cptvf_write_vq_doorbell()`.

## Control Flow
- Header-only state declaration: real control flow occurs in `cptvf_main.c`, `cptvf_mbox.c`, `cptvf_reqmanager.c`, and `cptvf_algs.c`.
- The structure layout makes clear that this implementation supports only `CPT_NUM_QS_PER_VF == 1`.

## Dependencies
- Includes Linux list primitives and the shared CPT register/protocol header.

## Integration Points
- `cptvf_main.c` owns queue allocation, IRQ setup, and device lifecycle.
- `cptvf_reqmanager.c` fills and consumes the command and pending queues defined here.
- `cptvf_algs.c` uses the exported request entry points to present Linux crypto algorithms on top of the VF.

## Risks
- Many data paths assume one queue per VF even though the types are array-based.
- Completion tracking uses raw callback pointers and a volatile completion address, so lifetime rules between queue teardown and in-flight requests are important.

## Test/Build Signals
- Build signal: all VF-side source files include this header and depend on its field names.
- Runtime signal: successful probe and asynchronous completion handling depend on the queue and pending-entry layout matching the implementation code.
