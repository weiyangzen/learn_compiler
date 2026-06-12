# Research: sources/linux/security/ipe/Kconfig
## Purpose
This Kconfig file defines build-time configuration for the Integrity Policy Enforcement LSM, including boot policy support, policy signature keyring choices, optional trust providers, and KUnit tests.

## Important APIs/Data Structures
- `SECURITY_IPE` enables the IPE LSM and selects audit, securityfs, PKCS#7 parsing, system data verification, and SHA-256 support.
- `IPE_BOOT_POLICY` embeds an initial policy file path.
- `IPE_POLICY_SIG_SECONDARY_KEYRING` and `IPE_POLICY_SIG_PLATFORM_KEYRING` control policy update verification trust roots.
- Trust-provider options expose dm-verity, signed dm-verity, fs-verity digest, and fs-verity builtin signature properties.
- `SECURITY_IPE_KUNIT_TEST` builds parser tests.

## Control Flow
Kconfig dependencies and selects determine which code paths compile. Trust provider options are selected automatically when corresponding kernel features exist, but can still gate property evaluation and LSM blob sizes.

## Dependencies
IPE depends on `SECURITY`, `SECURITYFS`, `AUDIT`, and `AUDITSYSCALL`. Optional properties depend on dm-verity or fs-verity configurations and signature support.

## Integration Points
The selected symbols affect `Makefile`, `ipe.c`, `eval.c`, `hooks.c`, parser tests, and policy signature verification behavior in `policy.c`.

## Risks
Configuration combinations define the policy language actually enforceable at runtime. A policy containing properties for disabled providers parses but evaluations for stubbed providers return false. Keyring verification options affect acceptance of policy updates.

## Test/Build Signals
Build all relevant combinations: IPE disabled, IPE enabled without optional providers, each trust provider enabled, platform/secondary keyring verification toggles, boot policy configured, and KUnit parser tests enabled.
