# Research: sources/linux/arch/riscv/include/asm/checksum.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `ip_fast_csum`, `do_csum`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `ip_fast_csum`, `do_csum`.
- Important data shapes include structs `struct in6_addr`.
- Notable macros/constants: `__ASM_RISCV_CHECKSUM_H`, `ip_fast_csum`, `do_csum`, `_HAVE_ARCH_IPV6_CSUM`.

## Control Flow
This file exposes behavior through helpers such as `ip_fast_csum`, `do_csum`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_RISCV_CHECKSUM_H, ifndef  CONFIG_32BIT, ifndef  CONFIG_32BIT.

## Dependencies
- Direct includes: `linux/in6.h`, `linux/uaccess.h`, `asm-generic/checksum.h`.
- Important build-time gates: `CONFIG_32BIT`.

## Integration Points
Integration happens through callers of `ip_fast_csum`, `do_csum`; neighbor headers such as `linux/in6.h`, `linux/uaccess.h`, `asm-generic/checksum.h`; type contracts like `struct in6_addr`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_32BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `ip_fast_csum`, `do_csum`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
