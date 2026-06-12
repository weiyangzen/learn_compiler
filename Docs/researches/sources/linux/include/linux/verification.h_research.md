# Research: sources/linux/include/linux/verification.h

## Purpose
Declares kernel signature verification APIs and keyring selection sentinels. It supports PKCS#7 and PE file signature verification for modules, firmware, kexec, and other trusted data paths.

## Important APIs/Data Structures
Defines special keyring selectors `VERIFY_USE_SECONDARY_KEYRING` and `VERIFY_USE_PLATFORM_KEYRING`, `system_keyring_id_check`, `enum key_being_used_for`, and functions `verify_pkcs7_signature`, `verify_pkcs7_message_sig`, and `verify_pefile_signature`.

## Control Flow
A caller selects a trust context, passes data and signature buffers or a PE image, and receives success or negative errno. The implementation parses PKCS#7 or PE signatures, validates against selected keyrings, and enforces the requested usage type.

## Dependencies
Includes errno and types headers, and forward-declares key and PKCS#7 message objects. It depends on the asymmetric key subsystem, system keyrings, PKCS#7 parser, and PE parser implementations.

## Integration Points
Used by module signing, firmware verification, kexec image validation, IMA/appraisal style paths, and platform keyring consumers.

## Risks
Wrong keyring selection can weaken trust decisions or reject valid signatures. The sentinel pointer constants must never be dereferenced. Usage enum values need to remain aligned with policy enforcement and audit messages.

## Test/Build Signals
Build signals include signature verification and keyring configurations. Runtime tests should cover valid and invalid PKCS#7 signatures, platform and secondary keyrings, PE verification, unsupported keyring IDs, and policy-specific rejection paths.
