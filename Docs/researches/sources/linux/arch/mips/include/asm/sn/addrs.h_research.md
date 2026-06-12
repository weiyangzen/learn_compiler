# Research: sources/linux/arch/mips/include/asm/sn/addrs.h

## Purpose
This header defines the generic SGI SN node-addressing model used by MIPS NUMA systems such as IP27/IP35. It turns NASIDs, widgets, and physical addresses into node-relative aliases, windows, and back-door addresses.

## Important APIs/Data Structures
The file is macro-centric. Major APIs include NASID decomposition/composition (`NASID_GET_META`, `NASID_MAKE`), node-base address constructors (`NODE_CAC_BASE`, `NODE_IO_BASE`, `NODE_UNCAC_BASE`, etc.), per-node address conversion helpers (`TO_NODE_*`), small-window helpers (`RAW_NODE_SWIN_BASE`, `SWIN_WIDGETADDR`, `NODE_SWIN_ADDR`), special alias ranges such as `UALIAS_BASE`, `LBOOT_BASE`, `IALIAS_BASE`, and a large family of back-door memory-directory/ECC macros like `BDDIR_ENTRY_LO`, `BDPRT_ENTRY`, and `BDECC_ENTRY`. It also pulls in platform-specific subheaders via `CONFIG_SGI_IP27` or `CONFIG_SGI_IP35`.

## Control Flow
There is no runtime function body, but the header does implement decision logic in macros. Configuration selects the SN0 versus SN1 address map. Some aliases exist only on IP27. C versus assembler consumers see different forms of `UINT64_CAST` and some back-door helpers are only available to C code because they dereference typed pointers or rely on helper functions like `cputoslice(smp_processor_id())`.

## Dependencies
The header includes `<asm/addrspace.h>` and `<asm/sn/kldir.h>`, conditionally includes `<asm/sn/sn0/addrs.h>` or `<asm/sn/sn1/addrs.h>`, and for C users also depends on `<linux/smp.h>` and `<linux/types.h>`. Many macros assume lower-level constants such as `NODE_SIZE_BITS`, `NASID_MASK`, `HSPEC_BASE`, and `HUB_NUM_WIDGET` exist in the selected platform-specific address header.

## Integration Points
Low-level memory-management, hub-register access, firmware handoff parsing, and NUMA-aware device access all integrate through these address constructors. Other SN headers in this subset, such as `agent.h`, `gda.h`, `launch.h`, and `nmi.h`, build directly on these macros.

## Risks
Address-construction headers are extremely sensitive to off-by-one and bit-shift bugs. This file also mixes physical, XKPHYS, and alias-space assumptions, with comments explicitly warning about expected address forms. Some macros dereference generated addresses directly, so misuse can become a hard machine check rather than a contained logic bug.

## Test/Build Signals
Build signal: successful preprocessing for IP27/IP35 variants and clean assembly/C consumption of the macros. Runtime signals are correct node-local versus remote address translation, correct small-window/big-window routing, and successful access to directory, ECC, boot, and alias regions on SN hardware.
