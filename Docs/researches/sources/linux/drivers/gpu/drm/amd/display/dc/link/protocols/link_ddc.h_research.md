# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.h

## Purpose
`link_ddc.h` declares the DDC/AUX/SCDC service interface used by the AMD display link protocol code. It exposes the transport-level operations implemented in `link_ddc.c` and defines shared constants for AUX workaround delays, default AUX timeout periods, and EDID segment sizing.

## Important APIs/Data Structures
The header exports constructors and destructors for `struct ddc_service`, transaction-mode setters, AUX-mode query helpers, AUX timeout configuration, generic DDC data querying, raw AUX transfer, retried AUX transfer, fixed-VS retimer configuration/query helpers, SCDC read/write helpers, dongle type assignment, and `get_ddc_pin`. The most important constants are `AUX_POWER_UP_WA_DELAY`, `I2C_OVER_AUX_DEFER_WA_DELAY`, `DPVGA_DONGLE_AUX_DEFER_WA_DELAY`, `LINK_AUX_DEFAULT_LTTPR_TIMEOUT_PERIOD`, `LINK_AUX_DEFAULT_TIMEOUT_PERIOD`, and `EDID_SEGMENT_SIZE`.

## Control Flow
This header has no executable control flow. It defines the callable surface expected by other link modules. The comments around `link_aux_transfer_with_retries_no_mutex` are operationally important: callers are told that mutex ownership must be handled by display manager code when accessing DPCD directly.

## Dependencies
It includes `link_service.h`, which provides the declarations for `struct dc_link`, `struct ddc_service`, `struct ddc_service_init_data`, `enum ddc_transaction_type`, `struct aux_payload`, `enum aux_return_code_type`, `struct ddc`, and related link-service types.

## Integration Points
The interface is consumed by DP capability detection for AUX timeout and DDC pin access, by DP PHY for receiver power writes via DPCD helpers, by HDMI paths for SCDC, and by any component needing DDC/I2C/AUX transport without knowing whether the endpoint is physical DDC or DPIA/DMUB AUX.

## Risks
The no-mutex AUX API can be misused if callers assume it serializes access. Constants in this header encode hardware/workaround timing assumptions; changing them alters low-level transport behavior across multiple display protocols. The header exposes raw transport helpers, so higher-level users need to preserve protocol sequencing.

## Test/Build Signals
Build validation should catch mismatches between prototypes and `link_ddc.c`. Runtime signals are indirect: EDID reads, DPCD AUX transactions, SCDC programming, and retimer access should continue to function through callers that include this header.
