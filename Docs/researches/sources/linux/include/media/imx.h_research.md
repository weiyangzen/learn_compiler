# Research: sources/linux/include/media/imx.h

## Purpose
Compatibility wrapper that exposes i.MX media definitions by including linux/imx-media.h.

## Important APIs/Data Structures
- No local data structures or functions; the public surface is the transitive include of linux/imx-media.h.

## Control Flow
Including this header routes consumers to the canonical i.MX media UAPI/internal definitions without adding local logic.

## Dependencies
- linux/imx-media.h.

## Integration Points
- Keeps media include paths stable for i.MX media drivers or legacy includes.

## Risks
- All behavior depends on the included header, so changes there affect consumers here.
- This file adds no guards against missing or incompatible linux/imx-media.h content.

## Test/Build Signals
A build including media/imx.h should succeed and expose expected i.MX media declarations from linux/imx-media.h.
