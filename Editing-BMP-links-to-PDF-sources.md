# Purpose
The Best Management Practices (BMP) Website is being resurrected. One of the issues is that in the previous iteration, local copies of BMP pdf's where used and linked to. We really would rather link to the primary source of the information and that's what this part of the resurrection process is about. How we do that. What is the workflow and execution?

## Steps
1. Identify which PDF's need to be replaced with a link to the external source. We'll need to know the HTML source file the internal PDF link is used, the text of the internal link (the target to be replaced), and the alternative link text (the source link replacement).
2. Set up a Google sheet where a set of volunteers can go through and create a replacement link for each problem PDF. The sheet will have Source HTML file, target internal PDF link, source external PDF link (to be added by volunteers).
3. We will also add an "owner" field to the sheet. Volunteers should assign themselves the owner of the links they are working on. Say, roughly, 10 at a time. That way we know who is working on what - and can avoid duplication and stepping on each others toes in this process.
## Workflow
![PDF Link Workflow](https://github.com/tsmcgrath/BMPStaging/blob/master/PDFLinkWorkflow_v2.png)

4. Once you have assigned the row or rows to yourself to review. Open the .pdf file to review contents. You can do open it from [this Github page](https://github.com/tsmcgrath/BMPStaging/tree/master/BMPpdfs) using the following sequence: Copy the pdf file name from the sheet. Open the Github folder with the files. Use [Cntrl]-F to "find" the name of the pdf file and double click on it to open it.
5. Using the "Title" or other important key phrases (like author; or source) in the PDF file Search for that string and see if you can find the same, or a more up-to-date version of the same, document hosted on a site that would be the "source" of the information.
6. If the new source matches the content of the internal PDF. Copy/paste the URL to it into the "New URL" cell that corresponds to that content.
7. Change the status field to "reviewed".

If you have to stop reviewing, please "unassign" any cells that you have not gotten to so someone else can pick them up.

## Thank you so much for your time and effort!
