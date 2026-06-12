# Research: sources/linux/arch/mips/include/asm/sn/klconfig.h

## Purpose
This header defines the SGI SN KLCONFIG hardware-discovery schema: boards, components, devices, inventory metadata, allocation headers, and helper macros used to walk the discovered hardware topology.

## Important APIs/Data Structures
It is the densest schema header in this subset. Important top-level types include `console_t`, `klc_malloc_hdr_t`, `kl_config_hdr_t`, `lboard_t`, `klinfo_t`, and a large family of component/device records such as `klcpu_t`, `klhub_t`, `klmembnk_t`, `klxbow_t`, `klbri_t`, `klioc3_t`, `klrou_t`, `klscsi_t`, and several device-specific leaf types. It also defines allocation and status constants (`KLCFGINFO_MAGIC`, board and component flag bits, max-slot/device counts), unions that overlay component/device variants, numerous pointer-conversion and traversal macros, and search helpers `find_lboard`, `find_component`, `find_first_component`, and `find_lboard_class`.

## Control Flow
The header has no executable implementation, but it encodes the traversal model used by platform code. A node’s KLCONFIG header points at a linked list of boards, boards point to component arrays or offsets, and helper macros convert node-relative offsets into typed kernel pointers. Compile-time platform selection is also substantial: IP27 and IP35 include different address and crossbar/router dependencies.

## Dependencies
Dependencies are broad: `<linux/types.h>`, `<asm/sn/types.h>`, SN address headers, `asm/sn/fru.h`, `asm/sn/agent.h`, ARC firmware types, hardware-inventory headers, and platform-specific router/xbow/xtalk support where enabled. The comments explicitly warn that PROM assembly depends on structure layout, so this file is a cross-boundary ABI with firmware.

## Integration Points
SGI SN inventory discovery, NUMA topology setup, console discovery, bridge/IOC3 enumeration, memory-bank reporting, and platform serviceability all integrate through this schema. Several other headers in this subset, including `fru.h`, `agent.h`, and `ioc3.h`, provide field types or component-specific payloads consumed here.

## Risks
The file explicitly warns that field reordering can break PROM assembly, which makes layout stability the primary risk. It also uses many offset-based pointer macros and unions, so a wrong size or type tag can misparse subsequent topology data. Because it models real discovered hardware, subtle schema mistakes may only appear on rare board combinations.

## Test/Build Signals
Build signal: successful compilation of SGI SN hardware-discovery and inventory code, plus absence of structure-layout breakage in any assembly users. Runtime signals are correct board/component enumeration, valid console and bridge discovery, and coherent hardware graphs on real SN systems.
