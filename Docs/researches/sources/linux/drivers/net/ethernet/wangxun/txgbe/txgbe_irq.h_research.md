# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.h

## Purpose
`txgbe_irq.h` declares TXGBE interrupt setup, enable, and teardown functions.

## important APIs/data structures
Declared APIs are `txgbe_irq_enable()`, `txgbe_request_queue_irqs()`, `txgbe_free_misc_irq()`, and `txgbe_setup_misc_irq()`. They operate on `struct wx` and `struct txgbe`.

## control flow
The header has no direct control flow. It supports open/up/close paths in `txgbe_main.c`.

## Dependencies
Consumers need `struct wx`, `struct txgbe`, and `bool` declarations from included source context.

## integration points
`txgbe_main.c` uses this header for IRQ lifecycle calls, and `txgbe_irq.c` provides the implementation.

## Risks
Prototype drift affects interface open/close. Since queue and misc IRQ setup are separate, callers must invoke and unwind them in the same order expected by the implementation.

## test/build signals
Successful TXGBE compilation validates declarations. Runtime validation is successful interrupt setup on interface open and clean free on close.
