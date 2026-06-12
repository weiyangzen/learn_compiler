# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_zec12/crypto.json

## Purpose
This file defines zEC12 CPU-M-CF crypto events for perf. It exposes counters for PRNG, SHA, DEA, and AES activity, including function counts, busy cycles, blocked functions, and blocked cycles.

## Important APIs/Data Structures
The file contains 16 event records using the standard event fields `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. Every record uses `Unit=CPU-M-CF`. Event codes run from `64` through `79`. The records are organized into four parallel instruction or coprocessor families: `PRNG_*`, `SHA_*`, `DEA_*`, and `AES_*`.

## Control Flow
The JSON data is parsed during perf event-table generation. Runtime control flow is in perf itself: an event alias requested by the user resolves to the zEC12 CPU-M-CF unit and the listed decimal event code.

## Dependencies
The file depends on zEC12 crypto counter support and on perf's pmu-events data format. Its descriptions depend on hardware definitions of coprocessor busy and blocked conditions. Names are shared with z196 crypto events, which makes consistency important for tooling and documentation.

## Integration Points
These event aliases integrate with the zEC12 model event map and are exposed through perf listing and stat collection. They complement the zEC12 basic and extended counters, giving users a focused view of cryptographic workload behavior.

## Risks
The close parallel structure makes copy errors plausible, especially between blocked function and blocked cycle entries. Event code or alias mismatches would be user-visible because perf treats these names as public event selectors. This file does not include the ECC additions found in the z17 crypto-six file.

## Test/Build Signals
Checks should include JSON validation, field presence, unique event names, unique event codes, and generation through perf's pmu-events build path. Runtime smoke testing can list or select representative PRNG, SHA, DEA, and AES aliases.
