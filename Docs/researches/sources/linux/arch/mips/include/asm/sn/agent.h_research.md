# Research: sources/linux/arch/mips/include/asm/sn/agent.h

## Purpose
This header provides the small SGI SN “agent” interface used to read or program the hub NIC register for a given CPU.

## Important APIs/Data Structures
The file defines no structs or functions. Its substantive API is a handful of macros: `HUB_NIC_ADDR(_cpuid)` on IP27, `SET_HUB_NIC`, `SET_MY_HUB_NIC`, `GET_HUB_NIC`, and `GET_MY_HUB_NIC`. Those macros synthesize a hub register address and then call `HUB_S` or `HUB_L` to write or read it.

## Control Flow
There is no runtime function body; macro expansion computes the target node from `cpu_to_node(_cpuid)` and, for “my” variants, from `cpuid()`. Platform selection is compile-time: IP27 gets the `HUB_NIC_ADDR` definition shown here, while IP35 support would come from the alternative included hub header.

## Dependencies
The header depends on `asm/sn/addrs.h`, `asm/sn/arch.h`, and a platform-specific hub header selected by `CONFIG_SGI_IP27` or `CONFIG_SGI_IP35`. It also assumes hub-access primitives `HUB_S` and `HUB_L`, plus helpers like `cpu_to_node` and `cpuid`, are defined elsewhere.

## Integration Points
Firmware handoff or platform-management code that needs to tag CPUs or inspect NIC values can include this header. It is also indirectly coupled to `hubmd.h` because the NIC address on IP27 is built from `MD_MLAN_CTL`.

## Risks
The macros perform direct hub register access, so a wrong CPU-to-node mapping or wrong underlying register constant writes the wrong physical hub. The interface is tiny and untyped, which keeps it simple but offers little protection against misuse.

## Test/Build Signals
Build signal: successful compilation under the selected SGI SN platform configuration. Runtime signals would be correct retrieval or programming of hub NIC state for both local and remote CPUs without misaddressing another node’s register block.
