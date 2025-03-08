An error you will sometimes see when using gggenes (or ggplot2 generally) is:

```{r}
Error in grid.Call(C_convert, x, as.integer(whatfrom), as.integer(whatto),  : 
  Viewport has zero dimension(s)
```

This error is not very informative, but very often it happens because the area available for the plot to be drawn in is too small.

The solution depends on your graphics device:

- If you are using RStudio, try making the pane with 'Plots' larger.
- If you are drawing to a windowed graphics device, try making the window larger.
- If you are drawing to a file, try making the size of the graphic larger (for example, with `ggsave()`'s `width` and `height` arguments).

Sometimes this error happens even when the drawing area is appropriately sized, because for whatever reason the graphics device has not initialised properly. Restarting the R session or running `dev.new()` will often fix it in this situation.