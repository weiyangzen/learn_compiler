# Research: sources/linux/net/rxrpc/utils.c

## Purpose
This file contains small shared RxRPC utility routines. In this subset it provides packet serial-number comparison that accounts for wraparound semantics.

## Important APIs/Data Structures
- `rxrpc_serial_cmp()` compares two 32-bit RxRPC serial values.
- The return values are `0` for equality, negative when the first serial is considered before the second, and positive when after.

## Control Flow
The function subtracts the two serials as unsigned values, handles equality, and interprets differences less than or equal to half the 32-bit serial space as forward ordering. Larger differences are treated as wraparound in the opposite direction.

## Dependencies
The implementation depends only on Linux integer types and RxRPC internal declarations from `ar-internal.h`.

## Integration Points
RxRPC protocol code can use this helper anywhere serial-number ordering matters, especially for ACKs, retransmission decisions, or packet event ordering across wraparound.

## Risks
The half-range boundary is the subtle part: callers must understand that this is cyclic ordering, not ordinary numeric comparison. Using it for non-serial counters would be incorrect.

## Test/Build Signals
Build is covered with AF_RXRPC. Unit-style checks should include equality, adjacent values, values around `UINT_MAX`, and exactly half-range differences.
