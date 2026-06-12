# Research: sources/linux/arch/mips/include/asm/sn/sn0/hubni.h

## Purpose
This header defines the IP27 hub Network Interface (NI) register map, routing tables, LLP control/status fields, and the typed error view for LLP port faults.

## Important APIs/Data Structures
The macro surface covers NI base offsets, status/revision fields (`NI_STATUS_REV_ID`, `NSRI_*`), reset/protection/global-parameter registers, vector PIO routing fields, aging controls, port parameter/error registers, and local/meta routing table entries. The main typed data structure is `hubni_port_error_t`, which overlays the NI port-error register with fields for link reset, internal error, bad message/destination, FIFO overflow, timeout counters, and retry/checkbit/sequence counters. The file also defines helper limits like `NI_LLP_RETRY_MAX` and the inline `get_region_shift()`.

## Control Flow
The header models multiple runtime flows. One path configures or inspects hub link state and LLP parameters; another uses vector PIO routing fields for remote transactions; a third interprets aging controls and routing tables. `get_region_shift()` contains the file’s only executable logic by reading `NI_STATUS_REV_ID` and choosing fine-region versus coarse-region shifts based on `NSRI_REGIONSIZE_MASK`.

## Dependencies
The file depends on `linux/types.h` for `u64` in C builds and on surrounding SN infrastructure for `UINT64_CAST` and `LOCAL_HUB_L`. It is also tightly coupled to the hub hardware’s routing-table and status-register layout.

## Integration Points
NASID/region calculations, routing-table setup, vector PIO support, link bring-up, and NI error reporting all integrate through this header. `hub.h` uses its status register definitions to implement `get_nasid()`.

## Risks
Routing and region geometry are foundational on SGI SN systems, so errors here misroute traffic or mispartition the machine. The file also encodes fatal LLP error masks and retry counters, which means consumers rely on it for both operational configuration and fault diagnosis.

## Test/Build Signals
Build signal: successful compilation of hub network-interface and routing code. Runtime signals are correct local-NASID extraction, correct coarse/fine region handling, stable link-up state, and meaningful LLP error decoding on link faults.
