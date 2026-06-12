# Research: sources/linux/include/acpi/platform/acenvex.h

## Purpose
Adds extra platform/compiler environment definitions after the main ACPICA environment setup, primarily by including platform-specific extension headers.

## Important APIs/Data Structures
The file itself is a preprocessor router. It conditionally pulls in compiler or OS extension headers such as GCC and Linux extras so that late overrides and helper macros are visible.

## Control Flow
Preprocessor conditionals mirror the environment selected in `acenv.h` and include the matching extension header when one exists.

## Dependencies
Depends on the same compiler and OS target macros as `acenv.h`; it assumes base environment configuration has already established the target.

## Integration Points
Used by ACPICA builds after core environment setup to expose extra macros such as Linux allocation/locking wrappers or GCC-specific cleanup workarounds.

## Risks
Including extension headers out of sequence can expose macros before prerequisite types are defined. Missing extension coverage may lead to subtle build differences between tools and kernel builds.

## Test/Build Signals
Successful ACPICA compilation for the selected compiler/OS pair validates the include routing. Linux builds exercise `aclinuxex.h`; GCC builds can exercise `acgccex.h`.
