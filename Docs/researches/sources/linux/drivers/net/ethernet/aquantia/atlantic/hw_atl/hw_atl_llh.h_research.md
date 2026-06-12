# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh.h

## Purpose

`hw_atl_llh.h` declares the public low-level hardware helper interface for Atlantic registers. It is the named API contract for `hw_atl_llh.c`: consumers include this header to configure or inspect NIC hardware without including the generated internal register map directly.

The header organizes declarations by hardware block: temperature sense, SMBus, global registers, statistics, interrupt control, RX DMA, generic registers, RX packet buffer/filter/offload controls, TX DMA/buffer/offload/scheduler controls, reset-disable controls, MSM indirect registers, PCI/PCS/MCP helpers, L3/L4 filters, MDIO interfaces, semaphores, and scratchpads.

## Important APIs/Data Structures

The only type declarations are `#include <linux/types.h>` and a forward declaration of `struct aq_hw_s`. All APIs accept `struct aq_hw_s *` and scalar `u32`, `u64`, or `u8` parameters and return either `void`, `u32`, or `u64`.

Important declaration groups:

- Register field setters/getters for temperature, SMBus, global reset, and firmware semaphores.
- Counter getters for DMA and MAC MSM statistics.
- Interrupt mapping, masking, status, reset, and RSC controls.
- RX/TX descriptor base, length, tail, status, head pointer, DCA, and interrupt moderation controls.
- RPB/RPF helpers for packet-buffer sizing, thresholds, flow control, L2 multicast/unicast/broadcast, RSS key/redirection programming, VLAN filters, Ethertype filters, and L3/L4 filters.
- RPO/TPO offload helpers for checksums, VLAN stripping/tag mode, LRO, LSO TCP flags, and loopback.
- TPB/TPS helpers for TX buffer, scheduling, traffic-class weights, and descriptor rate limiting.
- MSM, PCI, PCS PTP clock, MCP interrupt, MDIO, scratchpad, and firmware semaphore helpers.

The header deliberately does not expose register addresses, masks, or shifts; those are kept in `hw_atl_llh_internal.h`.

## Control Flow

As a header, this file has no executable control flow. Its practical flow is compile-time:

1. Include guard prevents duplicate declaration.
2. Linux integer types are made available.
3. `struct aq_hw_s` is forward-declared to avoid forcing consumers to include the full hardware struct definition.
4. Function declarations are grouped by hardware block.

The declared functions map one-to-one or near-one-to-one to definitions in `hw_atl_llh.c`.

## Dependencies

Direct dependency:

- `<linux/types.h>` for `u8`, `u32`, and `u64`.

Implicit dependencies:

- Consumers need a complete `struct aq_hw_s` definition from other Atlantic driver headers when they allocate or dereference the hardware object.
- Link-time dependency on `hw_atl_llh.c` for definitions.
- Semantic dependency on the register map in `hw_atl_llh_internal.h`, even though this header intentionally hides it.

## Integration Points

This header is the boundary between higher-level Atlantic driver logic and raw hardware register access. Chip initialization, queue setup, interrupt setup, statistics, firmware utility code, filter programming, PTP support, MDIO access, and power/reset paths can all depend on this interface.

It also keeps chip-specific implementation files from needing to know the exact address and bitfield macro names in the internal register-map header. That separation is important because the declarations form a stable named interface while the internal macro file remains a generated hardware contract.

## Risks

- The API exposes many indexed setters without encoding valid index ranges in the type system. Callers must respect descriptor, queue, filter, traffic-class, throttle, and DCA limits.
- Return values are raw hardware field encodings in many cases, not normalized driver-level enums. Callers must interpret them correctly.
- The header has broad scope and many similarly named functions, so copy/paste mistakes can compile while targeting the wrong block or field.
- Function names preserve some generated-style spelling such as `addresslswset` and `counter1get`, which can make API discovery error-prone.
- No inline documentation describes side effects such as latch clearing, write-one-to-clear behavior, or read timing requirements.

## Test/Build Signals

Compilation should verify that all declarations match definitions in `hw_atl_llh.c` and callers. Warnings for missing prototypes or incompatible declarations are useful signals because this header is the public contract for a large register helper surface.

Runtime signals are indirect: successful use of the header appears as working Atlantic probe/init, queue configuration, interrupts, filters, stats, MDIO access, PTP clock reads, and firmware semaphore interactions. API coverage is best achieved through hardware or emulation tests that exercise higher-level code paths using representative helpers from each declaration group.
