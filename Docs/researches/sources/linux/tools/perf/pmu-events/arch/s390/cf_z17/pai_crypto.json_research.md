# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z17/pai_crypto.json

## Purpose
This file defines z17 Processor Activity Instrumentation crypto events for perf. It maps a broad set of s390 cryptographic instruction functions to perf event aliases under the `PAI-CRYPTO` unit. The events count successful crypto function endings, generally described as functions ending with condition code zero.

## Important APIs/Data Structures
The file contains 173 event objects with the common fields `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. `Unit` is `PAI-CRYPTO` for every record. The event-code range starts at `4096` with the aggregate `CRYPTO_ALL` event and continues through instruction-family entries such as `KM_*`, `KMC_*`, `KMA_*`, `KMF_*`, `KMCTR_*`, `KMO_*`, `KIMD_*`, `KLMD_*`, `KMAC_*`, `PCC_*`, `PCKMO_*`, `KDSA_*`, and `PRNO_*`.

## Control Flow
The JSON itself has no branches or execution path. During the perf build, it is parsed into generated event tables. At runtime, perf resolves a selected alias to the `PAI-CRYPTO` PMU and its event code. The aggregate `CRYPTO_ALL` event gives users a single broad counter, while the per-instruction aliases provide finer attribution.

## Dependencies
The file depends on z17 PAI-CRYPTO PMU availability and on the perf pmu-events schema. It also depends on exact spelling of s390 crypto instruction family names, since those names are part of the perf user interface. The semantics of condition-code-zero completion are hardware-defined and are not computed by perf.

## Integration Points
These aliases appear through `perf list` for z17 systems and are used by `perf stat` or other perf frontends that can program the PAI crypto PMU. They integrate with the z17 CPU-M-CF crypto-six file by offering instruction-level PAI counters rather than the coarser CPU-M-CF function/cycle/blocking counters.

## Risks
The file is large and repetitive, so the main risks are duplicated codes, inconsistent naming, and accidental omission of one variant in an instruction family. Reserved entries such as `IBM_RESERVED_*` should remain clearly separated from public semantic counters. Because `CRYPTO_ALL` sums nonzero counters, users may misread it as interchangeable with the sum of all visible aliases if hardware filtering differs.

## Test/Build Signals
Build signals include valid JSON, successful pmu-events table generation, and uniqueness checks over all `PAI-CRYPTO` event names and event codes. Runtime smoke testing should confirm that `perf list` shows the aggregate and representative instruction-family aliases on a z17-capable perf build.
