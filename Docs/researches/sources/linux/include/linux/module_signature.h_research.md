# Research: sources/linux/include/linux/module_signature.h

## Purpose
`module_signature.h` declares the kernel-side interface for validating appended module signatures.

## Important APIs/Data Structures
It includes the UAPI module signature structure and exposes `mod_check_sig(const struct module_signature *ms, size_t file_len, const char *name)`.

## Control Flow
During module loading, signature metadata is parsed from the module image and passed to `mod_check_sig()` with the file length and module name. The implementation accepts or rejects the signature according to module signing policy.

## Dependencies
It depends on kernel types and the shared signature trailer layout from `uapi/linux/module_signature.h`.

## Integration Points
Used by the module loader when `CONFIG_MODULE_SIG` or related signature enforcement paths are active.

## Risks
File length and trailer parsing must be exact; off-by-one or stale UAPI layout assumptions can reject valid modules or weaken enforcement. The declaration is small but part of a security-sensitive load path.

## Test/Build Signals
Build with module signing enabled and disabled. Runtime signals include loading signed, unsigned, malformed, and wrong-key modules under permissive and enforced policies.
