# Research: sources/linux/drivers/parport/parport_ip32.c

## Purpose

This file implements the low-level parallel-port driver for the SGI IP32/O2 built-in TL16PIR552-compatible port. It supports basic SPP/PS2 operation, IRQs, hardware EPP, and FIFO-backed compatibility/ECP writes using PIO or MACE DMA.

## Important APIs/Data Structures

- `struct parport_ip32_regs` stores memory-mapped virtual addresses for standard, EPP, FIFO, configuration, and ECR registers.
- `struct parport_ip32_private` stores register addresses, cached/writable DCR bits, FIFO/PWord parameters, interrupt thresholds, local IRQ mode, and a completion for local waits.
- `struct parport_ip32_dma_data` tracks global MACE parallel DMA direction, mapped buffer, context pointers, remaining bytes, context index, IRQ state, and lock.
- Module parameters `features` and `verbose_probing` control feature enablement and probe logging.
- `parport_ip32_ops` is the default operation table, later patched with hardware SPP/EPP/ECP callbacks when probe enables those modes.

## Control Flow

- `parport_ip32_init()` prints the driver version and calls `parport_ip32_probe_port()`, storing the single supported port in `this_port`.
- Probe computes replicated ISA register addresses under MACE, allocates operations/private data, registers a parport skeleton, probes for a working ECR, tests FIFO parameters, requests the main parallel IRQ, optionally registers DMA context IRQs, patches operation callbacks, initializes hardware state, logs modes, and announces the port.
- Basic accessors read/write memory-mapped data/status/control registers while maintaining a cached DCR value and writable mask.
- EPP hardware routines switch to EPP mode, set direction, perform byte or string I/O on EPP data/address registers, detect/clear timeout, and return to PS2 mode.
- FIFO write paths choose DMA when `PARPORT_MODE_DMA` is set, otherwise PIO with polling or local interrupts. Both paths wait for FIFO service, write chunks, drain the FIFO, account residue, and restore idle state.
- Exit unregisters the port, DMA IRQs, main IRQ, private data, operation table, and parport reference.

## Dependencies

- SGI IP32/MACE hardware definitions from `<asm/ip32/mace.h>` and interrupt constants from `<asm/ip32/ip32_ints.h>`.
- DMA mapping, completion, spinlock, delay, scheduler, jiffies, and interrupt APIs.
- Generic parport core APIs and IEEE 1284 fallback operations.
- MIPS memory-mapped I/O helpers such as `readb`, `writeb`, `readsb`, `writesb`, `readq`, and `writeq`.

## Integration Points

- Built through `PARPORT_IP32`, which depends on `SGI_IP32`.
- Registers one parport with the shared parport subsystem and advertises modes based on feature flags and probe results.
- Main parallel interrupts either forward to `parport_irq_handler()` or wake local FIFO/DMA waiters, depending on `irq_mode`.
- DMA support uses MACE parallel context A/B interrupts and the Linux DMA mapping API.

## Risks

- The file documents incomplete ECP support: hardware ECP read data and ECP write address callbacks are missing.
- DMA only supports `DMA_TO_DEVICE`; `DMA_FROM_DEVICE` is guarded by `BUG_ON()`.
- FIFO state accounting has known edge cases, including a noted missing-byte problem when the printer is offline.
- Global DMA state and a single `this_port` mean the driver is designed for one built-in port only.
- Feature flags are modified during probing when FIFO, IRQ, or DMA setup fails, so later decisions depend on prior probe side effects.

## Test/Build Signals

- Build signal: requires SGI IP32/MACE architecture headers and `PARPORT_IP32`.
- Probe signal: successful initialization logs `SGI IP32 at 0x...` with enabled modes such as `PCSPP`, `TRISTATE`, `COMPAT`, `EPP`, `ECP`, and `DMA`.
- FIFO signal: verbose probing should report PWord size, FIFO depth, and interrupt thresholds.
- Runtime signal: hardware EPP transfers should clear timeout on failure and restore PS2 mode; FIFO writes should return short counts when nFault, signal, timeout, or residue occurs.
