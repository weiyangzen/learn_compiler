# Research: sources/linux/arch/mips/ralink/ill_acc.c

## Purpose
This file installs a debug IRQ handler that reports illegal memory-controller accesses on certain Ralink SoCs. It is a diagnostic aid for tracking invalid bus transactions from CPU or peripherals.

## Important APIs/data structures
- `ill_acc_ids[]`: textual labels for bus masters that can trigger illegal access events.
- `ill_acc_irq_handler()`: IRQ handler that decodes and reports offending access metadata.
- `ill_acc_of_setup()`: `arch_initcall` routine that locates the memory-controller device and requests the IRQ.

## Control flow
At `arch_initcall` time `ill_acc_of_setup()` skips RT5350, finds the `"ralink,rt3050-memc"` DT node, resolves its platform device and IRQ, requests the interrupt, clears any pending illegal-access status bit, and logs registration. When an illegal access interrupt fires, `ill_acc_irq_handler()` reads the offending address and type, decodes read/write, source ID, offset, and length fields, emits a `dev_err()` message, clears the interrupt status, and returns `IRQ_HANDLED`.

## Dependencies
- Ralink memory-controller register access helpers.
- OF platform-device lookup and IRQ mapping.
- Linux interrupt APIs.

## Integration points
- Built only when `CONFIG_RALINK_ILL_ACC` is enabled, which the Kconfig ties to certain SoCs.
- Hooks into the memory-controller DT node rather than defining its own platform device.

## Risks
- The driver deliberately does not support RT5350 because it “breaks” there; unsupported variants may still tempt accidental enablement.
- Failure to find the platform device or IRQ only logs errors and disables the feature.
- Diagnostic output occurs in IRQ context and could be noisy if a faulty device floods illegal accesses.

## Test/build signals
- Runtime log `irq registered` indicates successful setup.
- Triggering an illegal access should produce a detailed error string naming the bus master, address, offset, and length.
