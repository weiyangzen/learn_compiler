# Research: sources/linux/sound/pci/ctxfi/ctdaio.h

## Purpose

`ctdaio.h` declares the X-Fi Digital Audio Input/Output resource model, including logical DAIO types, DAO/DAI resources, operation tables, resource descriptors, and the DAIO manager interface.

## Important APIs and Data Structures

- `enum DAIOTYP` defines logical outputs and inputs: line outs, S/PDIF out/in, line in, dedicated mic, RCA, and internal-bay S/PDIF input.
- `struct daio` contains left and right generic resources, the logical type, and an output flag.
- `struct dao` extends `daio` for outputs with DAO ops, input mapper entries, manager, hardware pointer, and control block.
- `struct dai` extends `daio` for inputs with DAI ops, hardware pointer, and control block.
- `struct dao_desc`, `struct daio_desc`, and their MSR/passthrough/output fields describe allocation and reinitialization requests.
- `struct dao_rsc_ops` and `struct dai_rsc_ops` expose transmitter and receiver programming operations.
- `struct daio_mgr` owns the generic resource manager, locks, mapper list, default mapper entry, and DAIO allocation/enable/disable/mapper/commit callbacks.

## Control Flow

The header defines interfaces only. Callers request a `struct daio` from `daio_mgr->get_daio()`, cast it to `struct dao` or `struct dai` based on `output`, configure links through the relevant ops, commit hardware writes, and release through `put_daio()`.

## Dependencies

The header depends on `ctresource.h`, `ctimap.h`, Linux spinlock/list APIs, and ALSA card declarations. It forward-depends on the hardware table exposed through the implementation.

## Integration Points

`ctatc.c` uses DAIO resources to connect logical mixer outputs to hardware outputs and hardware inputs to SRC paths. `ctmixer` and ALSA controls indirectly affect DAIO state through ATC callbacks.

## Risks

The `output` flag determines the valid container type for a returned `struct daio`; incorrect casting will corrupt memory. The bitfield widths in descriptors cap representable type and MSR values. Manager mapper state must remain serialized by `imap_lock`.

## Test and Build Signals

Build signals are successful inclusion by `ctdaio.c` and `ctatc.c`. Runtime signals are valid DAIO allocation for all supported card models, correct left/right routing, and no null operation callbacks when ATC toggles outputs or S/PDIF status.
