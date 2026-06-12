# Research: sources/linux/arch/s390/kernel/relocate_kernel.S

## Purpose
This assembly file implements `relocate_kernel`, the low-level relocation loop used by the kexec/reboot path to copy the new kernel image to its destination pages and then transfer control or issue the re-IPL `diag 0x308`.

## Important APIs/data structures
- Entry point `relocate_kernel`.
- Embedded `load_psw` template and exported `relocate_kernel_len`.
- Consumes a `kimage_entry_t`-style indirection stream through `%r2`.

## Control flow
- The routine loops over entries fetched from `%r2`, interpreting tagged words as destination-page selectors, indirection-page links, done markers, or source-page selectors.
- For source entries it masks the physical page address and copies one `PAGE_SIZE` chunk from source to current destination with `mvcle`, retrying on overflow.
- On completion it either prepares a PSW at absolute address zero using the supplied start address `%r3` or skips directly to the diagnostic path when `%r3` is zero.
- Final control transfer is `diag %r0,%r0,0x308`, with `%r4` used as the subcode source.

## Dependencies
- s390 page constants and restart/re-IPL diagnostic interface definitions.
- The surrounding kexec/reboot machinery that constructs the tagged relocation list and supplies `%r3/%r4`.

## Integration points
- Used by the architecture’s crash/kexec relocation path rather than general runtime code.
- The exported `relocate_kernel_len` helps higher-level code size/copy this routine into a safe execution area.

## Risks
- The tag protocol is minimal and unchecked beyond bit tests; malformed relocation streams can copy wrong pages or loop incorrectly.
- Writing the transfer PSW at absolute zero is inherently destructive and only valid in the tightly controlled reboot path.

## Test/build signals
- Build signals: `SYM_CODE_START(relocate_kernel)`, local `load_psw`, and `relocate_kernel_len`.
- Validation is end-to-end: successful kexec/reboot relocation and correct execution handoff into the target kernel.
