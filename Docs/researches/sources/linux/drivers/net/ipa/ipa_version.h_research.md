# Research: sources/linux/drivers/net/ipa/ipa_version.h

## Purpose

This header defines the IPA hardware version enumeration and GSI execution environment IDs shared across IPA and GSI driver code.

## Important APIs/Data Structures

- `enum ipa_version` lists supported IPA generations from `IPA_VERSION_3_0` through `IPA_VERSION_5_5`, plus `IPA_VERSION_COUNT`.
- Version comments map IPA versions to associated GSI versions, such as IPA v5.0/GSI v3.0 and IPA v5.5/GSI v5.5.
- `enum gsi_ee_id` defines execution environments: AP, modem, microcontroller, and TrustZone.

## Control Flow

- This file has no runtime control flow; its constants drive version selection and conditional logic throughout IPA/GSI code.
- Callers compare `ipa->version` to these enum values for feature gates such as table hash support, cache-flush registers, and register layout changes.
- Execution environment IDs are used in register offset formulas and endpoint ownership checks.

## Dependencies

- Includes `<linux/types.h>` and otherwise stands alone.
- Downstream users include data tables, register descriptors, endpoint code, table code, and GSI code.

## Integration Points

- Register files export version-specific `struct regs` instances named after these versions.
- IPA data files and platform match code use these constants to select memory maps and resources.
- Table and endpoint code use version ordering to switch behavior at IPA v5.0 and other boundaries.

## Risks

- The comment explicitly requires updating `ipa_version_string()` when adding a version; forgetting that creates diagnostic drift.
- Enum ordering is used for `< IPA_VERSION_5_0` style comparisons, so inserting or reordering values incorrectly would break feature gates.
- GSI EE IDs are embedded in register offset expressions, so changing numeric values would corrupt hardware addressing.

## Test/Build Signals

- Build signals are successful compilation of all version-specific register and data files.
- Runtime signal is correct platform version matching and readable version strings in probe diagnostics.
- Feature tests should cover boundary versions such as v4.2, v4.9, v5.0, and v5.5.
