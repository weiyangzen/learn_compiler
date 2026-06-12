# Research: sources/linux/arch/mips/loongson2ef/common/Makefile

## Purpose
- Defines the shared Loongson 2E/2F common-code object set, plus optional serial, RTC, CS5536, PCI, and suspend components.

## Important APIs/Data Structures
- Always-linked objects cover setup, init, environment, time, reset, IRQ, Bonito IRQ handling, memory, machine typing, and platform support.
- Conditional lines gate `pci.o`, serial support, `uart_base.o`, `rtc.o`, `cs5536/`, and `pm.o`.

## Control Flow
- Kbuild always links the core bring-up objects, then adds feature-specific code according to config such as PCI, early printk, RTC, CS5536 southbridge support, and suspend.

## Dependencies
- Depends on the Loongson Kconfig symbols for UART, RTC, CS5536, PCI, early printk, and suspend.

## Integration Points
- This file defines what 'common Loongson 2E/2F support' actually means at link time.

## Risks
- Because serial and early-printk share `serial.o`, configuration drift here can accidentally remove both normal and early console support.

## Test/Build Signals
- Object selection and successful common-board bring-up are the practical signals.
