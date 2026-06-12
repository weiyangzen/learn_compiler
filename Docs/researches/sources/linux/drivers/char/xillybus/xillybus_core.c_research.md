# Research: sources/linux/drivers/char/xillybus/xillybus_core.c

## Purpose
Implements the transport-independent core of the PCIe/OF Xillybus driver. It handles interrupt-message parsing, IDT discovery, DMA buffer setup, character-device read/write semantics, seek/flush behavior, and endpoint teardown for FPGA-backed streams.

## Important APIs/Data Structures
- `xillybus_isr()`: parses the FPGA’s message buffer protocol and advances channel state for released buffers, EOF, quiesce acknowledgments, nonempty hints, and fatal errors.
- DMA/buffer helpers: `xilly_map_single()`, `xilly_get_dma_buffers()`, and `xilly_setupchannels()`.
- Discovery helpers: `xilly_obtain_idt()`, `xilly_scan_idt()`, and `xillybus_endpoint_discovery()`.
- File operations: `xillybus_read()`, `xillybus_write()`, `xillybus_open()`, `xillybus_release()`, `xillybus_llseek()`, and `xillybus_poll()`.
- Flush path: `xillybus_myflush()` plus asynchronous `xillybus_autoflush()` on a dedicated workqueue.

## Control Flow
Transport probes allocate an endpoint and call `xillybus_endpoint_discovery()`. Discovery writes endianness, bootstraps temporary DMA/message buffers with a bogus IDT, waits for the FPGA to quiesce and report the real IDT length, obtains and CRC-validates the IDT, allocates the final per-channel DMA rings, and then creates device nodes via `xillybus_init_chrdev()`. During runtime, the ISR processes hardware messages and updates channel ring indices and wait queues. Reads drain FPGA-to-host buffers, optionally request partial flushes or “send anything” operations, and manage EOF/hangup rules. Writes copy user data into host-to-FPGA buffers, submit them to hardware, and optionally auto-flush or synchronously flush. Open negotiates channel policy and initializes per-direction state; release sends close opcodes and, for read channels, waits cautiously for final EOF alignment. Removal destroys device nodes, quiesces the endpoint, and flushes the workqueue.

## Dependencies
- Shared types from `xillybus.h` and `/dev` helpers from `xillybus_class.h`.
- DMA mapping, MMIO register access, wait queues, workqueues, CRC32, and VFS file operations.
- Transport frontends that supply IRQs and mapped register windows.

## Integration Points
This file is the center of the PCIe/Open Firmware Xillybus stack. `xillybus_of.c` and `xillybus_pcie.c` only provide transport discovery and IRQ wiring; this core file owns the protocol with the FPGA, the `/dev` ABI behavior, and the DMA ring lifecycle.

## Risks
The code is highly stateful and concurrency-sensitive, with explicit lock-ordering rules and mixed ISR/workqueue/process-context mutation. The buffer-direction naming is easy to misunderstand, and many paths rely on FPGA protocol correctness, including IDT CRC validation and message counters. Timeout, partial-read, and autoflush behavior are intentionally subtle and are prime regression territory.

## Test/Build Signals
Build signals include successful linkage against DMA, CRC32, and exported class-helper symbols. Runtime signals include successful IDT discovery, correct creation of device files, reliable IRQ-driven buffer turnover, working blocking and nonblocking semantics, proper flush/seek behavior, and clean quiesce on removal. Fatal FPGA protocol errors are reported explicitly in logs and should be treated as high-signal failures.
