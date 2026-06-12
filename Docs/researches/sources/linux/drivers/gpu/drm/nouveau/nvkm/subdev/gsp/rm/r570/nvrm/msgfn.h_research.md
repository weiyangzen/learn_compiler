# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/msgfn.h

## Purpose
Defines R570 GSP asynchronous message/event function identifiers used by RM notification handling.

## Important APIs/Data Structures
Provides the enum values for firmware message events, including entries used by `r570_gsp_drop_post_nocat_record` to suppress noisy POST/NOCAT and lockdown notices below debug logging.

## Control Flow
Message-receive code gets a function ID from the GSP queue, matches it against these enum values, and dispatches or suppresses registered notifiers.

## Dependencies
Depends on `nvrm/nvtypes.h` and shared RPC/message helpers in `rm/rpc.h`.

## Integration Points
Used by R570 GSP API callbacks and the shared `r535_gsp_msg_ntfy_add` notification registry.

## Risks
Wrong IDs can drop important firmware messages or emit misleading logs. Because these are protocol constants, edits must track the exact R570 RM firmware version.

## Test/Build Signals
Build signals are enum references compiling. Runtime signals are expected GSP notifications appearing or being filtered, with no unknown-message spam in logs.
