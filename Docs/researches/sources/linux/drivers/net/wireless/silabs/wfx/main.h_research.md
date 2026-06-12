# Research: sources/linux/drivers/net/wireless/silabs/wfx/main.h

## Purpose
`main.h` declares WFX common probe/release APIs, platform data, firmware API comparison, and PDS sending.

## Important APIs/Data Structures
`struct wfx_platform_data` stores firmware/PDS filenames, optional wake GPIO, and SPI/clock sampling behavior. Public functions include `wfx_init_common()`, `wfx_probe()`, `wfx_release()`, `wfx_api_older_than()`, and `wfx_send_pds()`.

## Control Flow
Transport backends provide platform data and bus ops to `wfx_init_common()`, then call `wfx_probe()`. Release calls `wfx_release()`. Other modules use API comparison for firmware-version-specific behavior and `wfx_send_pds()` for debugfs PDS injection.

## Dependencies
It includes device and GPIO headers plus the general HIF API for firmware capability types.

## Integration Points
This is the shared entry-point header between bus backends, common probe logic, debugfs, BH, and firmware-version conditionals.

## Risks
Platform data filenames and wake GPIO semantics affect firmware boot and low-power behavior. API comparison must only be used after startup indication populates capabilities.

## Test/Build Signals
Signals include successful transport probe builds and runtime probe/release across SPI and SDIO.
