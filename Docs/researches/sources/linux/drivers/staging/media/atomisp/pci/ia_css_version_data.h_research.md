# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_version_data.h

## Purpose
This generated header stores static CSS release/version strings for ISP2400 and ISP2401 firmware/API builds.

## Important APIs/Data Structures
It defines `ISP2400_CSS_VERSION_STRING` and `ISP2401_CSS_VERSION_STRING`, each containing release, API, git, SDK, and user fields.

## Control Flow
There is no execution. Version assembly code selects or embeds these strings when reporting CSS version information.

## Dependencies
The file has no includes and is guarded by `__IA_CSS_VERSION_DATA_H`.

## Integration Points
`ia_css_get_version()` implementation is the expected consumer. Diagnostics and driver logs use the resulting string to identify the CSS binary/API vintage.

## Risks
The file is marked automatically generated; manual edits can make reported versions disagree with firmware. Hard-coded historical SDK paths and git IDs are metadata only and should not be treated as active build inputs.

## Test/Build Signals
Build validates macro availability. Runtime validation is version output containing the expected ISP2400 or ISP2401 string for the active platform.
