# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_cmd.h

## Purpose

`atomisp_cmd.h` declares the command-layer API implemented largely by `atomisp_cmd.c`. It exposes helper functions, IRQ entry points, ISP feature controls, CSS parameter copy/apply helpers, sensor/input setup, format negotiation, buffer flushing, raw exposure-id operations, and power management hooks to the rest of the AtomISP driver.

## Important APIs and Data Structures

- Forward declarations: `struct atomisp_device`, `struct ia_css_frame`, and included AtomISP internal types let the header publish APIs without owning the full implementation details.
- Hardware constants: `MSI_ENABLE_BIT`, `INTR_DISABLE_BIT`, `BUS_MASTER_ENABLE`, `MEMORY_SPACE_ENABLE`, `INTR_IER`, and `INTR_IIR` define PCI interrupt/config bit positions used by MSI setup code.
- Helper APIs: `atomisp_to_sensor_mipi_info()`, `atomisp_to_video_pipe()`, `atomisp_reset()`, `atomisp_buffers_in_css()`, `atomisp_buffer_done()`, `atomisp_flush_video_pipe()`, `atomisp_clear_css_buffer_counters()`, and `dump_sp_dmem()` expose common command helpers.
- IRQ APIs: `atomisp_msi_irq_init()`, `atomisp_msi_irq_uninit()`, `atomisp_isr()`, `atomisp_isr_thread()`, and `atomisp_assert_recovery_work()` integrate with the kernel IRQ/workqueue infrastructure.
- Feature-control APIs: the header declares get/set style functions for GDC/CAC, low light, XNR, noise reduction, temporal noise reduction, black level, edge enhancement, gamma, CTC, gamma correction, morph/GDC tables, MACC tables, 3A/DIS/DVS, color effects, bad pixel correction, video stabilization, fixed pattern noise, false color, white balance, digital zoom, and capture-pipe digital zoom.
- Parameter APIs: `atomisp_set_parameters()`, `atomisp_param()`, `atomisp_apply_css_parameters()`, `atomisp_free_css_parameters()`, `atomisp_cp_general_isp_parameters()`, `atomisp_cp_lsc_table()`, `atomisp_css_cp_dvs2_coefs()`, `atomisp_cp_morph_table()`, `atomisp_cp_dvs_6axis_config()`, and `atomisp_makeup_css_parameters()` form the public parameter-copying contract.
- Format/input APIs: `atomisp_try_fmt()`, `atomisp_set_fmt()`, `atomisp_get_padding()`, `atomisp_s_sensor_power()`, `atomisp_select_input()`, `atomisp_setup_input_links()`, `atomisp_port_to_mipi_port()`, `atomisp_get_pixel_depth()`, `get_atomisp_format_bridge_from_mbus()`, and `atomisp_is_mbuscode_raw()` connect V4L2 format negotiation with sensor/CSS state.

## Control Flow

The header groups APIs by use case rather than by strict subsystem. Typical stream setup enters through format and input helpers: select/power input, try or set a V4L2 format, configure media links, configure sensor padding, and then apply CSS format state. Streaming runtime then uses IRQ handlers to translate CSS events, calls buffer completion helpers to return frames and stats, and can invoke recovery work if CSS asserts. User controls and private ioctls call the feature and parameter setters, which update `atomisp_sub_device` parameter state and defer or apply CSS updates.

Per-frame parameter flow is represented by the declarations for `atomisp_set_parameters()`, `atomisp_handle_parameter_and_buffer()`, and `atomisp_flush_params_queue()`. Raw-buffer lock flow is represented by initialization, capture, and unlock declarations around exposure IDs. Power flow is represented by `atomisp_power_on()` and `atomisp_power_off()`, which are declared here for command/reset users even though their implementation is outside the listed sources.

## Dependencies

This header includes the UAPI AtomISP definitions, Linux interrupt and V4L2 headers, V4L2 subdev definitions, AtomISP internal state, and CSS type declarations from `ia_css_types.h` and `ia_css.h`. It depends on `atomisp_common.h` indirectly through users of `struct atomisp_format_bridge`, and it depends on `atomisp_compat.h` conceptually because many declared command functions wrap CSS adapter calls.

## Integration Points

- Internal driver modules include this header to call command functions without depending directly on `atomisp_cmd.c`.
- V4L2 ioctl/control code can use the feature-control declarations to implement get/set operations for userspace.
- File-operation or queue code can use `atomisp_to_video_pipe()`, buffer flushing, and parameter queue helpers.
- IRQ registration code uses `atomisp_isr()` and `atomisp_isr_thread()` as top and threaded handlers.
- Media/sensor setup code uses the input selection, power, padding, and format negotiation declarations.

## Risks

- The header exposes many broad state-mutating functions without encoding locking requirements in the type system. Callers must know which functions require `isp->mutex`, `pipe->irq_lock`, graph mutex, or streaming state.
- Several declarations accept raw pointers to user-facing data structures or CSS tables; misuse by callers can lead to invalid user-copy context, wrong ownership, or double-free patterns.
- The API surface mixes low-level hardware, V4L2, CSS, and userspace-control concerns, making accidental layering violations easy.
- Some functions return conventional negative errno values while others are void and report failures only through logs or state changes; callers need to inspect implementation behavior before relying on failure propagation.

## Test/Build Signals

- A successful build confirms that declarations stay aligned with `atomisp_cmd.c` and other AtomISP users.
- Sparse or compiler warnings are useful signals for pointer address-space mismatches in parameter/table APIs.
- Runtime call paths should validate lockdep assertions in helper functions such as buffer completion, per-frame handling, raw exposure operations, and media link setup.
- Ioctl/control tests should cover both read (`flag == 0`) and write paths for declared feature functions.
