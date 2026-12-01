# AI Use Log
- Tool/model & version: ChatGPT-6
- What I asked for: How do I properly conduct a DESeq2 analysis?
- Snippet of prompt(s): can you do a sample code for the process of DESeq2, I want to learn on my own and not copy everything?
- What I changed before committing: I made sure to use the correct dataset and relabeled the strings or 
- How I verified correctness (tests, sample data): I used my own datasets to verify the code and ensure that they were working properly

# AI Use Log
- Tool/model & version: Gemini 3.5 Flash
- What I asked for: Why isn't the DESeq2 packages running? 
- Snippet of prompt(s): why is there an error when im trying to run deseq
- What I changed before committing: Went on a different website to obtain the same code I learned in class, double checked the code for mistakes (spelling error), redownloaded all packages and dependencies.
- How I verified correctness (tests, sample data): Nothing I did to fix the issue worked so I just followed Gemini's suggestion and the code ran. 

# AI Use Log
- Tool/model & version: ChatGPT-6
- What I asked for: How to clean up my volcano plot code 
- Snippet of prompt(s): want to clean up this volcano plot code and make sure that it is correct
- What I changed before committing: I made sure the I pathed the correct files, adjusted the amount of genes to show on the graph, deleted the additional column of "NS" (but did end up keeping it after), and cleaned up some of the annotations to fit my project. I did also changed the original long labels of "Down + Up FDR<{:.2g}, LFC≤-{})" to simply "Downregulated Genes and Upregulated Genes". 
- How I verified correctness (tests, sample data): I first ran the original code with some corrections just to see how the plot would look like, then I cross reference the code that was generated (it was mostly the same, just wanted it to be on theme with my project and make the code easier to look at). Then I tested it out one more time but instead of 12 genes plotted, I reduced the number to 5 genes that will be plotted. 

- # AI Use Log
- Tool/model & version: ChatGPT-6
- What I asked for: How to prevent data from overlapping
- Snippet of prompt(s): i don't want the overlap is there a way i can fix that
- What I changed before committing: I deleted the original code that was there for the labeling of the volcano plot, didn't change how the plot would appear, such as the colors of upregulated and downregulated genes (I kept that the same)
- How I verified correctness (tests, sample data): I tested the code with 3, 5, and 10 data points for Upregulated and Downregulated genes to see if the code would be consistent. There was no overlap and the points were clearly labeled for the 3 and 5 points, but for 10 there was slight overlap. I will not be using the 10 data points plot.

- # AI Use Log
- Tool/model & version: Gemini 3.5 Flash
- What I asked for:  Corrections on my heatmap 
- Snippet of prompt(s): Explain the error that occurred 
- What I changed before committing: I edited the original code to match my project, put the correct file path, removed as much of the labeled TX2 gene information from the original code, and lowered the gene count from 30 to 10 to be displayed on the new heatmap. Then I changed the color of the heatmap from blue-white-red to green-pink. 
- How I verified correctness (tests, sample data): Ran the code with different gene counts (5 and 10), tested out different colors and chose the green-pink (Vanimo) because it showcased the results better. Gemini took my GES-1 counts and normalized the results so that the data would fit (I did not change or adjust anything here). However, I realized that the volcano plot and heatmap results do not match, but the heatmap that was generated looked good.

# AI Use Log
- Tool/model & version: ChatGPT-6
- What I asked for: How do I properly conduct a DESeq2 analysis?
- Snippet of prompt(s): can you do a sample code for the process of DESeq2, I want to learn on my own and not copy everything?
- What I changed before committing: I made sure to use the correct dataset and relabeled the strings or 
- How I verified correctness (tests, sample data): I used my own datasets to verify the code and ensure that they were working properly
