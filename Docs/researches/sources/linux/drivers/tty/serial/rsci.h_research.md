# Research: sources/linux/drivers/tty/serial/rsci.h

## Purpose
Declares the RSCI OF-data symbols used to connect the RSCI hardware backend with the shared Renesas SH SCI serial core.

## Important APIs/Data Structures
The header includes `sh-sci-common.h` for `struct sci_of_data` and declares `of_rsci_rzg3e_data`, `of_rsci_rzg3l_data`, and `of_rsci_rzt2h_data` as external `struct sci_of_data` objects.

## Control Flow
There is no executable control flow in this header. It provides declarations so other SCI code can reference the RSCI variant descriptors defined in `rsci.c`.

## Dependencies
Depends directly on `sh-sci-common.h` for the `struct sci_of_data` type and on include guards to prevent duplicate declarations.

## Integration Points
The declarations are the integration point between the RSCI implementation and shared SH SCI platform/OF matching code. Any source that includes this header can select one of the RSCI variant descriptors without knowing the RSCI register-level implementation details.

## Risks
The header is small, but symbol-name drift between this file and `rsci.c` would cause link failures. It intentionally exposes only OF-data objects; adding register or callback details here would increase coupling with the RSCI implementation.

## Test/Build Signals
Successful build and link of the SH SCI/RSCI configuration verifies that the three exported data objects are defined exactly once and visible to users of the header. Runtime validation comes indirectly through device-tree matching of the corresponding RSCI SoCs.
