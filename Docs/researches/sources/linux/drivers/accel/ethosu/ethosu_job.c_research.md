# Research: sources/linux/drivers/accel/ethosu/ethosu_job.c

## Purpose
- Implements Ethos-U job submission, reservation-fence dependency handling, DRM scheduler integration, IRQ completion, timeout recovery, and userspace submit IOCTL processing.

## Important APIs/Data Structures
- Scheduler hooks: `ethosu_job_run()`, `ethosu_job_timedout()`, `ethosu_job_free()`, `ethosu_sched_ops`.
- Job lifecycle helpers: `ethosu_job_push()`, `ethosu_job_cleanup()`, `ethosu_job_err_cleanup()`, `ethosu_job_hw_submit()`.
- IRQ handling: `ethosu_job_irq_handler()`, `ethosu_job_irq_handler_thread()`, `ethosu_job_handle_irq()`.
- Public setup and teardown: `ethosu_job_init()`, `ethosu_job_fini()`, `ethosu_job_open()`, `ethosu_job_close()`, `ethosu_ioctl_submit()`.
- Main runtime state: `struct ethosu_job`, per-device `in_flight_job`, scheduler, fence context, and locks in `struct ethosu_device`.

## Control Flow
- Submit IOCTL copies an array of `drm_ethosu_job` records, validates SRAM-region usage and BO presence, looks up the cmdstream BO, checks every referenced region BO against the prevalidated size bounds, then pushes each job through `ethosu_job_push()`.
- Push locks BO reservations, adds implicit dependencies based on prior BO fences, runtime-resumes the device, arms the scheduler job, stores the scheduler-finished fence as `inference_done_fence`, pushes the job into the scheduler, and attaches write fences to output BOs.
- `ethosu_job_run()` initializes the hardware completion fence, records the in-flight job under `job_lock`, and writes queue and region base registers to the NPU.
- IRQ completion clears the hardware interrupt, signals the in-flight fence, and drops the in-flight job pointer; timeout handling inspects progress via `NPU_REG_QREAD`, stops the scheduler, forces suspend/resume reset, and restarts scheduling.

## Dependencies
- Depends on `ethosu_gem.h` validation metadata, DRM scheduler, dma-fence and dma-resv APIs, runtime PM, and Ethos-U MMIO definitions.

## Integration Points
- This file is the execution core of the Ethos-U stack, consuming command-stream validation output and driving the hardware queue.
- Probe in `ethosu_drv.c` initializes this layer before exposing the DRM device.

## Risks
- The scheduler, runtime-PM, and fence lifetimes are interleaved; leaks or double puts would be difficult to debug.
- Timeout recovery assumes a full suspend/resume reset is safe for all queued state, so error handling depends on reset completeness.

## Test/Build Signals
- Build signals: successful registration of scheduler ops and threaded IRQ handling.
- Runtime signals: jobs gain correct implicit dependencies, IRQs signal completion fences, and timeout recovery resets the NPU and restarts scheduling.
