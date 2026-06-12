# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_mutex.c

## Purpose
This file implements NFP CPP mutexes using MU atomic operations. These locks coordinate access to shared firmware-managed resources between host endpoints and device firmware.

## Important APIs/Data Structures
The private `struct nfp_cpp_mutex` stores the CPP handle, target, recursion depth, address, and key. Public APIs include `nfp_cpp_mutex_init()`, `nfp_cpp_mutex_alloc()`, `nfp_cpp_mutex_free()`, `nfp_cpp_mutex_lock()`, `nfp_cpp_mutex_trylock()`, `nfp_cpp_mutex_unlock()`, and `nfp_cpp_mutex_reclaim()`.

## Control Flow
Allocation validates target/address/interface and checks the key stored next to the lock. Trylock validates the key, uses MU `test_set_imm` to atomically mark the lower lock bits, then writes the local interface owner. Blocking lock loops on trylock with sleep, warnings, and timeout. Unlock validates ownership and key before writing an unlocked value.

## Dependencies
It depends on CPP scalar accessors, CPP interface encoding, NFP MU target definitions, jiffies/sleep helpers, and logging macros from `nfp_cpp.h`.

## Integration Points
`nfp_resource.c` uses CPP mutexes for the global resource table and per-resource locks. NSP, NFFW, and HWInfo acquisition indirectly depends on this locking.

## Risks
The lock is valid only for MU 64-bit-aligned addresses. Damaged keys, wrong owners, interface mismatches, or reclaim misuse can corrupt firmware coordination. Blocking lock waits are polling-based because lock owners may be off-host.

## Test/Build Signals
Runtime signals include warning logs for long waits, timeout errors, `-EPERM` for key mismatch, and `-EACCES` for unlock by non-owner. Resource acquisition success is the main integration-level signal.
