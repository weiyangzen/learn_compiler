# Research: sources/linux/drivers/i2c/busses/i2c-exynos5.c

## Purpose
This driver supports Samsung Exynos5/Exynos7/ExynosAutoV9/Exynos8895 high-speed I2C controllers. It programs controller timing, uses auto-mode FIFO transfers, supports normal and atomic transfer paths, and performs variant-specific bus recovery.

## Important APIs/Data Structures
`struct exynos5_i2c` stores adapter, current message, completion, message pointer, IRQ, MMIO base, clocks, device, state, spinlock, transfer-done latch, atomic flag, operating clock, and variant data. `struct exynos_hsi2c_variant` captures FIFO depth and hardware type. `exynos5_i2c_algorithm` provides `.xfer`, `.xfer_atomic`, and functionality.

## Control Flow
`exynos5_i2c_probe()` reads `clock-frequency`, acquires `hsi2c` and optional `hsi2c_pclk`, maps registers, requests IRQ with `IRQF_NO_SUSPEND`, selects variant data from OF match, programs timings, resets hardware, registers the adapter, and disables clocks until transfers. `exynos5_i2c_xfer()` enables clocks, processes each message through `exynos5_i2c_xfer_msg()`, then disables clocks. Message start configures FIFO triggers, address, mode, interrupts, STOP behavior, and starts auto-mode transfer. The ISR handles variant-specific transaction status, FIFO RX/TX service, error mapping, interrupt shutdown, and completion. Atomic transfer disables the IRQ and polls interrupt status by invoking the ISR manually.

## Dependencies
The driver depends on OF platform matching, clocks, IRQs, completions, spinlocks, MMIO access, and Linux I2C core. It matches several Samsung HSI2C compatibles with variant data.

## Integration Points
OF child devices hang from the adapter node. System PM uses noirq callbacks to mark the adapter suspended/resumed and prepare/unprepare clocks. Variant timing logic adapts formulas for Exynos5, Exynos7, ExynosAutoV9, and Exynos8895.

## Risks
Timing calculation has strict divider/cycle constraints and fails probe if unsupported. `TRANS_DONE` is cleared on read, so the driver mirrors it in `trans_done`. Bus recovery is variant-gated and uses manual read/stop commands to pulse SCL. Atomic mode manually polls and calls the IRQ handler, which must remain safe with IRQ disabled.

## Test/Build Signals
Build requires Samsung platform clock/OF support and I2C. Runtime signals include timing setup at 100 kHz/400 kHz/1 MHz where supported, FIFO threshold behavior, IRQ and atomic transfers, NACK/arbitration/timeout handling, bus-idle checks after STOP, and noirq suspend/resume.
