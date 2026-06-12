# Research: sources/linux/kernel/irq/settings.h

## Purpose
`settings.h` centralizes internal accessor helpers for `irq_desc->status_use_accessors`, shielding most IRQ code from direct use of public `IRQ_*` flag names while descriptor status naming is being migrated. It provides typed predicates and mutators for per-CPU, balancing, trigger, request, threading, probing, auto-enable, polling, hidden, and debug settings.

## Important APIs/Data Structures
- The opening enum aliases public flag constants into private `_IRQ_*` names.
- Public flag macro names such as `IRQ_PER_CPU`, `IRQ_LEVEL`, and `IRQF_MODIFY_MASK` are deliberately redefined to `GOT_YOU_MORON` after aliasing to catch accidental direct use in internal code.
- `irq_settings_clr_and_set()` applies masked updates using `_IRQF_MODIFY_MASK`.
- Predicate/mutator helpers include `irq_settings_is_per_cpu()`, `irq_settings_set_per_cpu()`, `irq_settings_has_no_balance_set()`, `irq_settings_get_trigger_mask()`, `irq_settings_set_trigger_mask()`, `irq_settings_is_level()`, `irq_settings_can_request()`, `irq_settings_can_thread()`, `irq_settings_can_probe()`, `irq_settings_can_autoenable()`, `irq_settings_is_nested_thread()`, `irq_settings_is_polled()`, `irq_settings_disable_unlazy()`, `irq_settings_is_hidden()`, and `irq_settings_no_debug()`.

## Control Flow
There is no runtime control flow beyond inline bit operations. Including files read or modify descriptor status via these helpers. The macro poisoning occurs at compile time and forces maintainers to use the accessor functions rather than raw public constants after this header has been included.

## Dependencies
This header depends on IRQ flag definitions, `struct irq_desc`, `u32`, boolean types, and trigger masks from the generic IRQ headers. It is consumed by IRQ core files that include `internals.h` or directly include this header.

## Integration Points
`manage.c`, `pm.c`, `proc.c`, `resend.c`, `spurious.c`, and other IRQ internals use these helpers to decide whether IRQs can be requested, threaded, balanced, auto-enabled, probed, displayed, or replayed. Trigger helper state is synchronized with `irq_data` trigger bits when chip trigger type changes.

## Risks
Because the header poisons public macro names, include ordering matters: code that still expects raw `IRQ_*` constants after including this header will fail to compile. The helpers directly mutate `status_use_accessors`, so missing lock protection must be handled by callers. Masked updates only honor `_IRQF_MODIFY_MASK`; flags outside that mask are intentionally ignored by `irq_settings_clr_and_set()`.

## Test/Build Signals
The main signal is successful compilation of IRQ internals without raw poisoned macro use. Runtime behavior is reflected through request permission, per-CPU setup, trigger-level handling, no-debug behavior, proc hidden filtering, and resend/spurious decisions that consume these helper predicates.
