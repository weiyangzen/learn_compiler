# Research: sources/linux/drivers/usb/host/xhci-caps.h

## Purpose
`xhci-caps.h` defines bit extraction and capability macros for xHCI host-controller capability registers, following xHCI specification section 5.3. It centralizes decoding of core capability, structural, capability-parameter, doorbell, runtime-register, and HCCPARAMS2 fields.

## Important APIs and Data Structures
- `HC_LENGTH()` and `HC_VERSION()` decode `hc_capbase`.
- `HCS_MAX_SLOTS()`, `HCS_MAX_INTRS()`, and `HCS_MAX_PORTS()` decode `HCSPARAMS1`.
- `HCS_IST_VALUE()`, `HCS_IST_UNIT`, `HCS_ERST_MAX()`, `HCS_MAX_SP_HI()`, `HCS_MAX_SP_LO()`, and `HCS_MAX_SCRATCHPAD()` decode `HCSPARAMS2`.
- `HCS_U1_LATENCY()` and `HCS_U2_LATENCY()` decode `HCSPARAMS3`.
- `HCC_*`, `CTX_SIZE()`, `HCC_MAX_PSA()`, and `HCC_EXT_CAPS()` decode `HCCPARAMS1`.
- `DBOFF_MASK` and `RTSOFF_MASK` mask doorbell and runtime register offsets.
- `HCC2_*` macros decode second capability-parameter features such as U3 entry, large ESIT payload, extended TBC, extended property, trusted I/O, and eUSB2 capabilities.

## Control Flow
This header contains no runtime control flow. Consumers include it to decode little-endian register values after reading xHCI capability registers. Macros are pure bit operations and `BIT()` constants.

## Dependencies
The file depends only on `<linux/bits.h>` for `BIT()`. Correct use depends on callers passing CPU-endian register values, usually after MMIO reads and endian conversion performed elsewhere in the xHCI driver.

## Integration Points
The xHCI core uses these macros while initializing controller limits, sizing contexts and scratchpad buffers, locating extended capabilities, mapping doorbells/runtime registers, and enabling feature-specific behavior. The file is a shared decoding contract for the broader xHCI host driver.

## Risks
Macros do not validate reserved values or impossible combinations; callers must handle controller errata and sanity checks. `CTX_SIZE(_hcc)` relies on C operator precedence and expects `_hcc` to be a simple expression or safely parenthesized by the caller where needed. Capability definitions must track xHCI specification revisions to avoid missing newer bits.

## Test and Build Signals
Build coverage is from xHCI driver compilation. Runtime signals include correct controller initialization, proper max slots/interrupters/ports sizing, correct scratchpad allocation, correct context size selection, and correct mapping of doorbell/runtime register regions.
