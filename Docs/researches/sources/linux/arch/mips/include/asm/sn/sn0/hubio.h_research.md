# Research: sources/linux/arch/mips/include/asm/sn/sn0/hubio.h

## Purpose
This header defines the IP27 hub I/O-interface register map, field encodings, and typed unions for inspecting or programming widget, LLP, translation, and I/O error state.

## Important APIs/Data Structures
The file contains several layers of API. First it maps friendly names like `IIO_WIDGET`, `IIO_LLP_CSR`, and `IIO_BTE_STAT_0` onto raw register offsets. It then defines a large register/field constant set for widget status/control, interrupt destination, graphics flow control, scratch registers, ITTE counts, LLP reset bits, and more. Finally it exposes typed unions such as `hubii_wid_t`, `hubii_wcr_t`, `hubii_wstat_t`, `hubii_ilcsr_t`, and other register-view structs for bitfield inspection.

## Control Flow
There is no executable function body, but the header models hardware control flow closely. Software can identify widget type/revision, program widget control and LLP parameters, inspect retry/time-out conditions, configure interrupt destinations, and manage BTE engines through the named offsets and unions. The separation between friendly aliases and raw offsets shows it is intended for both readable software and close alignment with hardware documentation.

## Dependencies
The header is consumed under SN0 hub builds and assumes generic hub access macros and types like `u64` are available. Some constants also depend on more generic address definitions such as the big-window numbering scheme used elsewhere in SN I/O code.

## Integration Points
SGI SN hub I/O management, widget enumeration, BTE support, interrupt routing, and diagnostic code all integrate through this header. `asm/sn/io.h` in this subset directly depends on several constants defined here.

## Risks
This is a broad hardware register contract. Single-bit mistakes or incorrect union layouts will misprogram the hub I/O block. Because it covers control, status, interrupt routing, and DMA/BTE state, a defect here can surface as anything from missing devices to hard I/O faults.

## Test/Build Signals
Build signal: successful compilation of hub-I/O, widget, and BTE-consuming code on IP27. Runtime signals are correct widget identification, stable LLP link status, proper interrupt delivery, and expected BTE or window-translation behavior.
