# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/TODO.txt

## Purpose
This TODO documents unstaging requirements for the Sun6i ISP driver.

## Important APIs/Data Structures
The file names required future interfaces: uAPI support and documentation for hardware module configuration, statistics data structures, statistics reporting, and libcamera userspace support that consumes statistics and adapts configuration.

## Control Flow
There is no executable control flow. It is process guidance for moving the driver out of staging.

## Dependencies
The items depend on kernel uAPI design, documentation, driver-side statistics support, and userspace integration in libcamera.

## Integration Points
The TODO relates directly to `sun6i_isp_params.c`, which already provides a metadata output node for configuration, and to the allocated stats table in `sun6i_isp.c`, which is not yet exposed as a full statistics reporting interface in the listed files.

## Risks
Without documented uAPI and statistics reporting, userspace cannot reliably tune ISP modules. Staging status indicates interfaces may still change.

## Test/Build Signals
There are no build signals. Completion signals would include documented uAPI headers, statistics buffers/events, and libcamera support demonstrating closed-loop ISP control.
