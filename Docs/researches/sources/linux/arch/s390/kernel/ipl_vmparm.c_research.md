# Research: sources/linux/arch/s390/kernel/ipl_vmparm.c

## Purpose
Extracts VM IPL parameter strings from a CCW IPL parameter block and converts them into normalized ASCII for presentation to higher-level code and sysfs.

## Important APIs/Data Structures
- `ipl_block_get_ascii_vmparm(char *dest, size_t size, const struct ipl_parameter_block *ipb)`: the file’s single public helper.
- Consumes `ipb->ccw.vm_flags`, `ipb->ccw.vm_parm_len`, and `ipb->ccw.vm_parm`.

## Control Flow
- The helper checks whether VM parameters are present via `IPL_PB0_CCW_VM_FLAG_VP` and a positive length.
- It copies at most `size - 1` bytes into the destination buffer.
- It scans the EBCDIC bytes to detect lowercase characters; if none are present, it lowercases the whole string in EBCDIC first.
- It then converts the buffer from EBCDIC to ASCII and appends a null terminator.

## Dependencies
- Depends on `asm/ebcdic.h` for `EBC_TOLOWER` and `EBCASC`.
- Depends on `asm/ipl.h` for the IPL parameter block definitions and flags.
- Uses `linux/minmax.h` and `linux/string.h`.

## Integration Points
- `ipl.c` uses this helper for `ipl_vm_parm_show()` and for reIPL VM parameter presentation.
- The helper encapsulates firmware/control-program string quirks so higher-level code sees plain ASCII.

## Risks
- Case-detection is heuristic: if at least one EBCDIC lowercase byte is present, the string is treated as mixed case and left unchanged before ASCII conversion.
- The function assumes `size > 0`; callers should not pass a zero-sized destination buffer.
- Truncation is explicit and silent apart from the returned length.

## Test/Build Signals
- The file is small and self-contained; compile failures would mostly come from drift in the `ipl_parameter_block` layout or EBCDIC helper APIs.
- Runtime validation comes from sysfs exposure of VM parameters on z/VM IPL paths.
