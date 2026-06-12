# Research: sources/linux/drivers/staging/octeon/ethernet-tx.h

## Purpose
Declares transmit entry points and lifecycle helpers for Octeon Ethernet.

## Important APIs/Data Structures
Declares normal TX `cvm_oct_xmit()`, POW TX `cvm_oct_xmit_pow()`, `cvm_oct_transmit_qos()`, global TX init/shutdown, and per-device TX shutdown.

## Control Flow
No runtime flow. Netdev ops and driver probe/remove use these declarations to connect TX implementation to the core.

## Dependencies
Callers must include networking definitions for `struct sk_buff` and `struct net_device`.

## Integration Points
Included by `ethernet.c` and implemented mostly by `ethernet-tx.c`. `cvm_oct_transmit_qos()` is declared here but not implemented in the listed source set.

## Risks
The unused/unimplemented `cvm_oct_transmit_qos()` declaration can mislead future callers. Declaration drift would break netdev op assignment.

## Test/Build Signals
Build should resolve normal and POW transmit functions plus TX lifecycle helpers from `ethernet-tx.o`; no listed file calls `cvm_oct_transmit_qos()`.
