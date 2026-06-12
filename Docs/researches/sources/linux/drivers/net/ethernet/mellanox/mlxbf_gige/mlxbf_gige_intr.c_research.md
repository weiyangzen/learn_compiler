# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_intr.c

## Purpose
`mlxbf_gige_intr.c` owns interrupt handlers and IRQ allocation for the BlueField Gigabit Ethernet driver. It separates error, receive-packet, and LLU/PLU event interrupts.

## Important APIs And Data Structures
- `mlxbf_gige_error_intr()` handles hardware/software/TX error status bits and updates `struct mlxbf_gige_stats`.
- `mlxbf_gige_rx_intr()` schedules NAPI after hardware masks receive interrupts.
- `mlxbf_gige_llu_plu_intr()` is a placeholder handler for LLU/PLU events.
- `mlxbf_gige_request_irqs()` and `mlxbf_gige_free_irqs()` manage the three IRQ lines stored in `struct mlxbf_gige`.

## Control Flow
Open-time setup calls `mlxbf_gige_request_irqs()`, which requests the error IRQ first, then RX, then LLU/PLU, unwinding earlier requests on failure. When an error interrupt fires, the handler reads `INT_STATUS`, increments counters for asserted error bits, clears all error bits by writing them back, and deliberately leaves the receive-packet bit to the RX path.

The RX interrupt handler relies on hardware auto-masking the receive interrupt and schedules NAPI. NAPI later unmasks receive interrupts after it drains work. Close-time cleanup frees all three IRQs.

## Dependencies
- Linux interrupt APIs: `request_irq()`, `free_irq()`, `irqreturn_t`, and NAPI scheduling.
- Register definitions for interrupt status, mask, and error bits from `mlxbf_gige_regs.h`.
- Shared private state and stats from `mlxbf_gige.h`.

## Integration Points
- `mlxbf_gige_main.c` requests IRQs after NAPI is enabled and frees them during stop.
- `mlxbf_gige_rx.c` completes NAPI and re-enables receive interrupts by clearing the mask bit.
- Ettool reports the error counters maintained by this file.

## Risks
- Clearing interrupt status bits incorrectly can drop receive notifications or leave errors latched.
- RX scheduling assumes hardware masks receive interrupts before invoking the handler; if that contract changes, interrupt storms are possible.
- IRQ request unwind must remain balanced with `free_irq()` to avoid leaked handlers or freeing unrequested IRQs.
- Stats updates happen in interrupt context and are not strongly synchronized with ethtool reads.

## Test/Build Signals
- Build coverage requires the composite driver to link the IRQ functions used by main.
- Runtime signals include successful IRQ requests during `ip link set up`, NAPI scheduling on RX traffic, and ethtool-visible error counters.
- Fault testing should trigger each error bit and verify it is counted and cleared without disrupting RX interrupts.
