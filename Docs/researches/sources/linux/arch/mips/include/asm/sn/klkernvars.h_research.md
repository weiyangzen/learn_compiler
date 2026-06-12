# Research: sources/linux/arch/mips/include/asm/sn/klkernvars.h

## Purpose
This header defines the small SGI SN kernel-variables block used to publish read-only and read-write mapped-kernel base addresses per node.

## Important APIs/Data Structures
The main data structure is `kern_vars_t`, which stores a magic, read-only NASID, read-write NASID, and the corresponding base physical addresses. The header also defines assembly-visible field offsets and the identifying `KV_MAGIC` value.

## Control Flow
There is no executable logic. The structure supports a simple consumer flow: verify the magic, then read the RO/RW node and base-address fields to convert mapped kernel addresses into local physical addresses.

## Dependencies
The file depends on `asm/sn/types.h` for `nasid_t` when compiling the C structure. It is also semantically tied to mapped-kernel support, since that is the only obvious consumer of the base-address data.

## Integration Points
`asm/sn/mapped_kernel.h` uses `hub_data(n)->kern_vars.kv_ro_baseaddr` and `.kv_rw_baseaddr`, so this header defines the payload behind that translation logic. It therefore bridges early node metadata with address-conversion helpers used by mapped-kernel code.

## Risks
The structure is tiny but layout-sensitive because assembly offsets are exported. If the magic or base-address fields are wrong, mapped-kernel address translation will produce incorrect physical addresses and likely fail very early.

## Test/Build Signals
Build signal: successful compilation of SGI SN mapped-kernel code and any assembly that uses the offsets. Runtime signals are correct RO/RW section translation for mapped kernels on multi-node systems.
